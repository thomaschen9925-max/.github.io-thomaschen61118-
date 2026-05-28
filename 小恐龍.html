<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dino Game</title>

<style>
body{
    margin:0;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background:#f4f4f4;
    overflow:hidden;
    font-family:Arial;
}

canvas{
    background:white;
    border:2px solid black;
}
</style>
</head>
<body>

<canvas id="gameCanvas" width="800" height="350"></canvas>

<script>

const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

const gravity = 0.8;

const BASE_SPEED = 6;
const MAX_SPEED = 12;

let gameSpeed = BASE_SPEED;

let frameCount = 0;
let nextSpawnTime = 0;

let dino;
let obstacles = [];

let score = 0;
let highScore = 0;

let gameState = "start";

let dinoFrame = 0;
let dinoFrameTimer = 0;

let lastTime = 0;

// ===== 可變跳躍 =====
let isHoldingJump = false;
let jumpHoldTime = 0;

const MAX_HOLD_TIME = 300; // 0.3秒
const MIN_JUMP = -10;
const MAX_JUMP = -18;

function initDino(){

    dino = {
        x:50,
        y:240,
        width:44,
        height:47,
        dy:0,
        grounded:true
    };
}

function startGame(){

    initDino();

    obstacles = [];

    score = 0;

    frameCount = 0;

    gameSpeed = BASE_SPEED;

    dinoFrame = 0;
    dinoFrameTimer = 0;

    nextSpawnTime = 90;

    gameState = "playing";
}

function createObstacle(){

    // 避免障礙物太多
    if(obstacles.length > 5) return;

    const types = [
        { width:25, height:40 },
        { width:30, height:65 },
        { width:40, height:35 }
    ];

    const type =
        types[Math.floor(Math.random()*types.length)];

    obstacles.push({
        x:canvas.width,
        y:290 - type.height,
        width:type.width,
        height:type.height
    });
}

function drawDino(){

    ctx.fillStyle = "#444";

    // 身體
    ctx.fillRect(
        dino.x,
        dino.y,
        dino.width,
        dino.height
    );

    // 眼睛
    ctx.fillStyle = "white";

    ctx.fillRect(
        dino.x + 30,
        dino.y + 8,
        6,
        6
    );

    // 腳
    ctx.fillStyle = "#444";

    if(!dino.grounded){

        ctx.fillRect(
            dino.x + 8,
            dino.y + 40,
            8,
            7
        );

        ctx.fillRect(
            dino.x + 25,
            dino.y + 40,
            8,
            7
        );

    }else{

        if(dinoFrame === 0){

            ctx.fillRect(
                dino.x + 5,
                dino.y + 40,
                10,
                7
            );

            ctx.fillRect(
                dino.x + 25,
                dino.y + 40,
                6,
                7
            );

        }else{

            ctx.fillRect(
                dino.x + 5,
                dino.y + 40,
                6,
                7
            );

            ctx.fillRect(
                dino.x + 25,
                dino.y + 40,
                10,
                7
            );
        }
    }
}

function drawObstacles(){

    ctx.fillStyle = "green";

    for(let ob of obstacles){

        ctx.fillRect(
            ob.x,
            ob.y,
            ob.width,
            ob.height
        );
    }
}

function drawGround(){

    ctx.beginPath();

    ctx.moveTo(0,290);
    ctx.lineTo(canvas.width,290);

    ctx.stroke();
}

function drawScore(){

    ctx.fillStyle = "black";

    ctx.font = "20px Arial";

    ctx.fillText(
        "Score: " + score,
        canvas.width - 170,
        30
    );

    ctx.fillText(
        "High: " + highScore,
        canvas.width - 170,
        60
    );
}

function drawStartScreen(){

    ctx.fillStyle = "rgba(255,255,255,0.85)";

    ctx.fillRect(
        0,
        0,
        canvas.width,
        canvas.height
    );

    ctx.fillStyle = "black";

    ctx.font = "48px Arial";

    ctx.fillText(
        "Dino Game",
        canvas.width/2 - 130,
        110
    );

    ctx.font = "22px Arial";

    ctx.fillText(
        "Hold SPACE to Jump Higher",
        canvas.width/2 - 150,
        170
    );

    ctx.fillText(
        "Press SPACE to Start",
        canvas.width/2 - 120,
        210
    );

    ctx.font = "24px Arial";

    ctx.fillText(
        "High Score: " + highScore,
        canvas.width/2 - 90,
        280
    );
}

function drawGameOverScreen(){

    ctx.fillStyle = "rgba(255,255,255,0.85)";

    ctx.fillRect(
        0,
        0,
        canvas.width,
        canvas.height
    );

    ctx.fillStyle = "red";

    ctx.font = "50px Arial";

    ctx.fillText(
        "GAME OVER",
        canvas.width/2 - 165,
        110
    );

    ctx.fillStyle = "black";

    ctx.font = "28px Arial";

    ctx.fillText(
        "Score: " + score,
        canvas.width/2 - 60,
        180
    );

    ctx.fillText(
        "High Score: " + highScore,
        canvas.width/2 - 100,
        230
    );

    ctx.font = "22px Arial";

    ctx.fillText(
        "Press SPACE to Restart",
        canvas.width/2 - 135,
        300
    );
}

function jump(power){

    if(
        dino.grounded &&
        gameState === "playing"
    ){

        dino.dy = power;
        dino.grounded = false;
    }
}

function update(currentTime){

    const deltaTime =
        currentTime - lastTime;

    lastTime = currentTime;

    ctx.clearRect(
        0,
        0,
        canvas.width,
        canvas.height
    );

    // ===== 開始畫面 =====
    if(gameState === "start"){

        drawGround();
        drawDino();
        drawStartScreen();
    }

    // ===== 遊戲中 =====
    if(gameState === "playing"){

        frameCount++;

        // 長按跳躍
        if(isHoldingJump){

            jumpHoldTime += deltaTime;

            if(jumpHoldTime > MAX_HOLD_TIME){
                jumpHoldTime = MAX_HOLD_TIME;
            }
        }

        // 限制最高速度
        gameSpeed = Math.min(
            BASE_SPEED + frameCount / 1000,
            MAX_SPEED
        );

        // 腳步動畫
        dinoFrameTimer += deltaTime;

        if(dinoFrameTimer > 100){

            dinoFrame =
                (dinoFrame + 1) % 2;

            dinoFrameTimer = 0;
        }

        // 重力
        dino.y += dino.dy;
        dino.dy += gravity;

        if(dino.y >= 240){

            dino.y = 240;
            dino.dy = 0;
            dino.grounded = true;

        }else{

            dino.grounded = false;
        }

        // 生成障礙物
        if(frameCount >= nextSpawnTime){

            createObstacle();

            nextSpawnTime =
                frameCount +
                Math.floor(Math.random()*80) +
                90;
        }

        // 更新障礙物
        for(let i = obstacles.length - 1; i >= 0; i--){

            let ob = obstacles[i];

            ob.x -= gameSpeed;

            // 離開畫面
            if(ob.x + ob.width < 0){

                obstacles.splice(i,1);

                score++;

                continue;
            }

            // 碰撞
            if(
                dino.x < ob.x + ob.width &&
                dino.x + dino.width > ob.x &&
                dino.y < ob.y + ob.height &&
                dino.y + dino.height > ob.y
            ){

                if(score > highScore){
                    highScore = score;
                }

                gameState = "gameover";
            }
        }

        drawGround();
        drawDino();
        drawObstacles();
        drawScore();
    }

    // ===== Game Over =====
    if(gameState === "gameover"){

        drawGround();
        drawDino();
        drawObstacles();
        drawGameOverScreen();
    }

    requestAnimationFrame(update);
}

function handleKeyDown(e){

    if(e.code === "Space"){

        e.preventDefault();

        // 開始
        if(gameState === "start"){

            startGame();
            return;
        }

        // 重開
        if(gameState === "gameover"){

            startGame();
            return;
        }

        // 開始蓄力
        if(
            gameState === "playing" &&
            dino.grounded &&
            !isHoldingJump
        ){

            isHoldingJump = true;
            jumpHoldTime = 0;
        }
    }
}

function handleKeyUp(e){

    if(e.code === "Space"){

        if(isHoldingJump){

            isHoldingJump = false;

            // 0 ~ 1
            let ratio =
                jumpHoldTime / MAX_HOLD_TIME;

            // 線性插值
            let power =
                MIN_JUMP +
                (MAX_JUMP - MIN_JUMP) * ratio;

            jump(power);
        }
    }
}

document.addEventListener(
    "keydown",
    handleKeyDown
);

document.addEventListener(
    "keyup",
    handleKeyUp
);

initDino();

requestAnimationFrame(update);

</script>

</body>
</html>
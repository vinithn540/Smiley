# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
index.html
```python

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smiley Face</title>

  <!-- Internal CSS -->
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f1f5f9;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .container {
      background: #ffffff;
      padding: 24px;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
      text-align: center;
    }

    h2 {
      color: #0f172a;
      margin-bottom: 16px;
    }

    canvas {
      border: 2px solid #cbd5e1;
      border-radius: 8px;
      background-color: #ffffff;
      display: block;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Smiley Face</h2>
    <canvas id="smileyCanvas" width="400" height="400"></canvas>
  </div>

  <!-- Internal JavaScript -->
  <script>
    const canvas = document.getElementById('smileyCanvas');
    const ctx = canvas.getContext('2d');

    // 1. Face Circle (Yellow)
    ctx.beginPath();
    ctx.arc(200, 200, 140, 0, Math.PI * 2, true);
    ctx.fillStyle = '#facc15';
    ctx.fill();
    ctx.lineWidth = 4;
    ctx.strokeStyle = '#1e293b';
    ctx.stroke();

    // 2. Left Eye
    ctx.beginPath();
    ctx.arc(150, 155, 16, 0, Math.PI * 2, true);
    ctx.fillStyle = '#1e293b';
    ctx.fill();

    // 3. Right Eye
    ctx.beginPath();
    ctx.arc(250, 155, 16, 0, Math.PI * 2, true);
    ctx.fillStyle = '#1e293b';
    ctx.fill();

    // 4. Smiling Mouth (Semi-circle arc)
    ctx.beginPath();
    ctx.arc(200, 215, 80, 0.15 * Math.PI, 0.85 * Math.PI, false);
    ctx.lineWidth = 8;
    ctx.lineCap = 'round';
    ctx.strokeStyle = '#1e293b';
    ctx.stroke();
  </script>
</body>
</html>
```
style.css
```python
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f5fb;
    color: #25243a;
    min-height: 100vh;
}

.header {
    background: #ffffff;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo {
    font-size: 35px;
}

.brand h1 {
    font-size: 23px;
    color: #6750e8;
}

.brand p {
    color: #888;
    font-size: 12px;
    margin-top: 4px;
}

.status {
    color: #16a36a;
    font-size: 13px;
}

.container {
    max-width: 1250px;
    margin: 35px auto;
    padding: 0 20px;
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 25px;
}

.toolbar, .workspace {
    background: white;
    padding: 22px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.04);
}

.tool-section {
    margin-bottom: 27px;
}

.tool-section h3 {
    font-size: 14px;
    margin-bottom: 15px;
}

.tools {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 9px;
}

.tool {
    background: #f5f4fc;
    border: 1px solid #eceaf7;
    border-radius: 9px;
    padding: 12px 5px;
    cursor: pointer;
    color: #555;
    font-size: 17px;
    transition: 0.2s;
}

.tool span {
    display: block;
    font-size: 11px;
    margin-top: 6px;
}

.tool:hover, .tool.active {
    background: #6750e8;
    color: white;
    border-color: #6750e8;
}

.color-row, .size-row {
    display: flex;
    align-items: center;
    gap: 12px;
}

#colorPicker {
    width: 45px;
    height: 38px;
    border: none;
    background: none;
    cursor: pointer;
}

#colorValue, #sizeValue {
    font-size: 12px;
    color: #777;
}

.presets {
    display: flex;
    gap: 10px;
    margin-top: 14px;
}

.presets button {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid white;
    outline: 1px solid #ddd;
    cursor: pointer;
}

.presets button:hover {
    transform: scale(1.15);
}

#brushSize {
    width: 100%;
    accent-color: #6750e8;
    cursor: pointer;
}

.action-btn {
    display: block;
    width: 100%;
    padding: 11px;
    margin-bottom: 10px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    background: #f1f0f9;
    color: #555;
}

.action-btn:hover {
    opacity: 0.85;
}

.danger {
    background: #fff0f0;
    color: #e54848;
}

.primary {
    background: #6750e8;
    color: white;
}

.workspace {
    min-width: 0;
}

.canvas-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.canvas-heading h2 {
    font-size: 20px;
}

.canvas-heading p {
    font-size: 12px;
    color: #999;
    margin-top: 6px;
}

.canvas-label {
    background: #f2f0ff;
    color: #6750e8;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 11px;
}

.canvas-container {
    width: 100%;
    border: 2px dashed #d8d4ef;
    border-radius: 10px;
    overflow: hidden;
    background: white;
}

canvas {
    display: block;
    width: 100%;
    height: 500px;
    cursor: crosshair;
    touch-action: none;
}

.hint {
    text-align: center;
    color: #999;
    font-size: 12px;
    margin-top: 17px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #999;
    font-size: 12px;
}

@media (max-width: 800px) {
    .container {
        grid-template-columns: 1fr;
    }

    .toolbar {
        order: 2;
    }

    .workspace {
        order: 1;
    }
}

@media (max-width: 500px) {
    .header {
        padding: 15px;
    }

    .status {
        display: none;
    }

    .canvas-heading {
        align-items: flex-start;
        gap: 10px;
    }

    canvas {
        height: 350px;
    }
}
```

## OUTPUT
![alt text](<Screenshot 2026-12-08 114413.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.

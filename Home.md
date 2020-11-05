# SoftUni Canvas

This is a simple app, demonstrating the use of HTML5 canvas. There is an engine that exposes several drawing methods and event listeners. All of your logic can be places inside `./js/app.js` and use the provided methods to visualize results.

#### Contents:
[Installation](#install-and-run)

[How to Use](#how-to-use)

[Ideas](#ideas)


## Install and Run

You need a github profile, in order to download the project with the actions **"fork"** and **"check out"**. The app must be served locally, used an HTTP server. I recommned `lite-server`, since it's very simple to use. Just follow these steps:

### Fork the project
This will create a copy of the project in your own library. Look for the **Fork** button in the upper right of the page.
[[images/fork.png]]

### Download the project files to your computer
If you have a GitHub client or CLI, check out the fork to your computer. If you don't, or you are not familiar with it, just download the project as a ZIP, so you may launch the app and edit the code. Click the green **Code** drop down and select **Download ZIP**.
[[images/download.png]]

### Install `lite-server`
You need a local HTTP server to be able to launch the app without hosting. You don't need to perform this step if you have another server already installed. Make sure you have **Node** and **NPM** installed, then open a **terminal window** (`Windows key + R`, then type `cmd` and press enter) and execute the following command:

> `npm install -g lite-server`

Note the `-g` flag, this creates a global installation, that can be ran from anywhere on your computer.

### Open project in VS Code
Just open the project folder in the IDE.

### Launch the project!
Bring up the VS Code console (`Ctrl+~`), type `lite-server` and press enter. The project should load for a few seconds and launch automatically in your browser.

### Edit the files!
You can now make changes to the code. When you save your files, the browser will automatically refresh.

## How to Use

### Canvas and Coordinates

The page contains the so-called canvas, which is a 800x600 pixels area, on which you may draw. Coordinates 0,0 are located in the upper-left corner and 800,600 - in the lower-right. That means the x-positive direction is from left to right, and y-positive - from top to bottom.

[[images/coords.png]]

### Files and Functions

Inside the file `./js/app.js` there are two functions: `config` and `app`. The `config` function returns an object with a list of file names. Initially, it will include all files that ship with the project, but you can add more. Just drop the files inside the `./assets/` folder and add their names to this list.

The `app` function receives a single parameter - the object `draw`. This object contains all functions for drawing on the page. They are as follows:

#### Clear the canvas
```javascript
draw.clear()
```
Clear the canvas. This makes the canvas completely wihte.

#### Display grid
```javascript
draw.grid()
```
Draw a square grid. Each square is 50x50 pixles. The darkers grid is 200x200 pixels. You don't need the grid, but it's usefull to gauge screen coordinates.

#### Draw Iamges
```javascript
draw.image(fileName, x, y, scale)

// Example: draw a cat at coordinates [300;300], scaled down to 25% of original size:
draw.image('cat.png', catPosition.x, catPosition.y, 0.25);
```
Draw an image file on the canvas, centered at the specified coordinates and scale. The filename must match one of the files inside `config`. All files must be placed inside the folder `./assets/`. The file type is not important, as long as it's an image. If scale is not provided, it will be drawn at 1:1 scale (full size).

#### Draw Colored Rectangle
```javascript
draw.rect(x, y, w, h, color)

// Example: draw blue rectangle at coordinates [100;50], with size 200x30 pixels:
draw.rect(100, 50, 200, 30, 'blue');
```
Draw a rectangle with upper-left corner at `x,y` coordinates and specified width and height. Color can be a string (red, green, blue, yellow, etc.) or a CSS hexadecimal color (#6f4d56, etc.). If not provided, the rectangle will be **black**.

#### Draw Colored Circle
```javascript
draw.circle(x, y, radius, color)

// Example: draw green circle at coordinates [400;600] with radius 50 pixels:
draw.circle(400, 600, 50, 'green');
```
Draw a circle, centered at coordinates `x,y`and with specified radius and color. Color can be a string (red, green, blue, yellow, etc.) or a CSS hexadecimal color (#6f4d56, etc.). If not specified, the color will be **red**.

#### Draw Text
```javascript
draw.text(content, x, y, color)

// Example: draw the text 'Hello, Canvas!' in orange color, at coordinates [120;70]:
draw.text('Hello, Canvas!', 120, 70, '#ff9900');
```
Display the given text. The coordinates are the lower-left corner of the text. Color can be a string (red, green, blue, yellow, etc.) or a CSS hexadecimal color (#6f4d56, etc.). If not specified, the color will be **black**.

### Detect User Input
The function `onClick` and `onKey` will be executed every time the user clicks on the canvas, or presses a key on the keyboard. You can place code in there that responds to user input, such as detecting a button click, or if the arrow keys are being pressed. You can open the Dev Tools console (F12) and see what is printed on the console. In the example project, you should be able to move the cat using the arrow keys, and place mice on the canvas by left-clicking on it.

## Ideas
Everything inside the `app.js` file is achieved using tools you should be familiar with from the JS Fundamentals course. Play around with the provided drawing functions by calling them inside the `start()` function. Once you see how they work, you may attempt ti implement something more interesting. Here are some ideas for you:
* Create a colored label: draw a rectangle and place some text over it
* Detect a mouse click at specific coordinates: print `true` on the console if the user clicks withing a specified range on the page
* Create clickable button: combine the previous two tasks and print `true` on the console if the user has clicked within the coordinates of the button
* Draw a message on the canvas when the user clicks the button
* Detect the distance between the cat and any of the mice: use the `catPosition` object and the `mice` array from the example and print on the distance between them. Use Pythagoras' theorem to calculate the distance!
* Remove a mouse, if the cat gets close to it: extend the previous task and remove from the array any mouse that is "caught" by the cat
* **(advanced)** Open the `engine.js` file and look at the code at lines 33-50. What happens when you add a function `render` and add it to the returned object of `app()`? Try adding a `render` function and move all of your drawing code inside.
* **(advanced)** Use the newly created `render` function and make the mice move around and chase them with your cat!
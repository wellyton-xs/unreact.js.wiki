welcome to unreact tutorial, now we gonna learn how to write your
first unreact program!

first create a index html and js file.

    touch index.html
    touch index.js

now, after body create a script tag with type module and set
source as your index.js file.

`<script src="./homepage.js" type="module"></script>`

in index.js import a tag from unreact 

`import { h1 } from "unreact"`

now call tag function see your browser and unreact.

`h1({}, "hey, look at this sh*t!")`

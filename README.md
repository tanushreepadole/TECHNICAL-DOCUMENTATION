# TECHNICAL-DOCUMENTATION


<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Technical Documentation Page</title>
    <link rel="stylesheet" href="styles.css">
  </head>

  <body>
  <main id="main-doc">
<nav id="navbar">
  <header>JavaScript Documentation</header>

  <a class="nav-link" href="#Introduction">Introduction</a>
  <a class="nav-link" href="#Variables">Variables</a>
  <a class="nav-link" href="#What_you_should_already_know">What you should already know</a>
  <a class="nav-link" href="#JavaScript_and_Java">JavaScript and Java</a>
  <a class="nav-link" href="#Hello_world">Hello world</a>
</nav>







<section class="main-section" id="Introduction">
  <header>Introduction</header>
<p>JavaScript is a cross-platform, object-oriented scripting language</p>
<P> It is a small and lightweight language. Inside a host environment (for example, a web browser), JavaScript can be connected to the objects of its environment to provide programmatic control over them.</p>
</section>
<section class="main-section" id="What_you_should_already_know">
<header>What you should already know</header>
<p>This guide assumes you have the following basic background:</p>

<p>A general understanding of the Internet and the World Wide Web (WWW).
Good working knowledge of HyperText Markup Language (HTML).</p>
</section>
<section class="main-section" id="JavaScript_and_Java">
<header>JavaScript and Java</header>
<p>JavaScript and Java are similar in some ways but fundamentally different in some others. The JavaScript language resembles Java but does not have Java's static typing and strong type checking.</p><p> JavaScript follows most Java expression syntax, naming conventions and basic control-flow constructs which was the reason why it was renamed from LiveScript to JavaScript.</p>
<code>for(let i=0;i<5;i++){}</code>
<ul>
<li>Client-side JavaScript extends the core language by supplying objects to control a browser and its Document Object Model (DOM). 
</li>
<li>For example, client-side extensions allow an application to place elements on an HTML form and respond to user events such as mouse clicks, form input, and page navigation.</li>
<li>Server-side JavaScript extends the core language by supplying objects relevant to running JavaScript on a server.
  <code>function test(){}</code>
</li>
<li> For example, server-side extensions allow an application to communicate with a database,</li>
<li> provide continuity of information from one invocation to another of the application, or perform file manipulations on a server</li>
</ul>
</section>
<section class="main-section" id="Hello_world">
<header>Hello world
</header>
<p>To get started with writing JavaScript, open the Scratchpad and write your first "Hello world" JavaScript code:
  <code>let arr = [1,2,3];</code>
  <code>let arr = [1,2,3];</code>
</p>
<p>Select the code in the pad and hit Ctrl+R to watch it unfold in your browser!</p>
</section>
<section class="main-section" id="Variables">
<header>Variables
</header>
<p>You use variables as symbolic names for values in your application. The names of variables, called identifiers, conform to certain rules.</p>
<code>let x = 10;</code>
<p>
A JavaScript identifier must start with a letter, underscore (_), or dollar sign ($); subsequent characters can also be digits (0-9). Because JavaScript is case sensitive, letters include the characters "A" through "Z" (uppercase) and the characters "a" through "z" (lowercase).</p>
</section>
  </main>
  </body>
</html>





body {
  margin: 0;
  font-family: Arial;
  display: flex;
}


#navbar {
  width: 250px;
  height: 100vh;
  overflow-y: auto;
  position: fixed;
  border-right: 2px solid #ccc;
  background: #f4f4f4;
  padding: 10px;
}

#navbar header {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 10px;
}

.nav-link {
  display: block;
  padding: 8px;
  text-decoration: none;
  color: black;
  border-bottom: 1px solid #ccc;
}



.main-section {
  margin-bottom: 40px;
}

code {
  background: #eee;
  display: block;
  padding: 5px;
  margin: 5px 0;
}


@media (max-width: 768px) {
  #navbar {
    position: relative;
    width: 100%;
    height: auto;
  }

  #main-doc {
    margin-left: 0;
  }

# Front-end Style Guide

## Layout

The designs were created to the following widths:

- Mobile: 375px
- Desktop: 1440px

> 💡 These are just the design sizes. Ensure content is responsive and meets WCAG requirements by testing the full range of screen sizes from 320px to large screens.

## Colors

### Primary

- Pink 400: #ce9797;
- Red 500: #f96262;

### Neutral

- Gray 900: hsl(0, 6%, 24%);

### Gradients

- Linear, 135deg, from hsl(0, 0%, 100%), to hsl(0, 100%, 98%);
- Linear, 135deg, from hsl(0, 80%, 86%), to hsl(0, 74%, 74%);

## Typography

### Body Copy

- Font size: 16px

### Font

- Family: [Josefin Sans](https://fonts.google.com/specimen/Josefin+Sans)
- Weights: 300, 400, 600

> 💎 [Upgrade to Pro](https://www.frontendmentor.io/pro?ref=style-guide) for design file access to see all design details and get hands-on experience using a professional workflow with tools like Figma.



:root {
  --pink-400: hsl(0, 36%, 70%);
  --red-500: hsl(0, 93%, 68%);
  --gray-900: hsl(0, 6%, 24%);
  --pink-light: hsl(0, 80%, 86%);
  --pink-medium: hsl(0, 74%, 74%);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  font-family: "Josefin Sans", sans-serif;
  color: var(--gray-900);
  background: hsl(0, 100%, 98%);
}

.container {
  min-height: 100vh;
  display: flex;
}

.content {
  width: 57.5%;
  min-height: 100vh;
  padding: 64px 11%;
  display: flex;
  flex-direction: column;
  background:url("images/bg-pattern-desktop.svg") no-repeat center / cover,
    linear-gradient(135deg, hsl(0, 0%, 100%), hsl(0, 100%, 98%));
}

.content header {
  margin-bottom: 60px;
}

.content header img {
  display: block;
  width: 158px;
  height: auto;
}

.content h1 {
  max-width: 445px;
  margin-top: auto;
  margin-bottom: 24px;
  font-size: 64px;
  font-weight: 600;
  line-height: 1.08;
  letter-spacing: 17px;
  text-transform: uppercase;
  color: var(--gray-900);
}

.content h1::first-line {
  font-weight: 300;
  color: var(--pink-400);
}

.content p {
  max-width: 445px;
  margin-bottom: 40px;
  color: var(--pink-400);
  font-size: 16px;
  line-height: 1.75;
}

.content form {
  position: relative;
  width: 445px;
  max-width: 100%;
  height: 56px;
  margin-bottom: auto;
  padding: 0;
}

.content label {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
}

.content input {
  width: 100%;
  height: 56px;
  padding: 0 120px 0 32px;
  border: 1px solid hsla(0, 36%, 70%, 0.55);
  border-radius: 28px;
  outline: none;
  background: transparent;
  font-family: "Josefin Sans", sans-serif;
  font-size: 16px;
  color: var(--gray-900);
}

.content input::placeholder {
  color: hsla(0, 36%, 70%, 0.7);
}

.content input:focus {
  border-color: var(--pink-400);
  box-shadow: 0 0 0 3px hsla(0, 36%, 70%, 0.12);
}

.content button {
  position: absolute;
  top: 0;
  right: 0;
  width: 100px;
  height: 56px;
  border: 0;
  border-radius: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--pink-light), var(--pink-medium));
  box-shadow: 0 15px 24px hsla(0, 36%, 70%, 0.28);
  cursor: pointer;
  transition: transform 180ms ease, filter 180ms ease, box-shadow 180ms ease;
}

.content button:hover {
  transform: translateX(3px);
  filter: brightness(1.05);
  box-shadow: 0 18px 28px hsla(0, 36%, 70%, 0.38);
}

.content button:focus-visible {
  outline: 3px solid var(--gray-900);
  outline-offset: 3px;
}

.content button span,
.content button img {
  display: block;
}

.hero-image {
  width: 42.5%;
  min-height: 100vh;
  overflow: hidden;
}

.hero-image picture,
.hero-image img {
  width: 100%;
  height: 100%;
  display: block;
}

.hero-image img {
  object-fit: cover;
  object-position: center;
}

@media (max-width: 700px) {
  .container {
    min-height: 100vh;
    flex-direction: column;
  }

  .content {
    order: 2;
    width: 100%;
    min-height: 0;
    padding: 64px 32px 92px;
  }

  .content header {
    position: absolute;
    top: 0;
    left: 0;
    z-index: 2;
    width: 100%;
    height: 84px;
    margin: 0;
    padding: 31px 32px;
    background: hsl(0, 100%, 100%);
  }

  .content header img {
    width: 100px;
  }

  .hero-image {
    order: 1;
    width: 100%;
    min-height: 250px;
    height: 250px;
    margin-top: 84px;
  }

  .hero-image picture,
  .hero-image img {
    height: 250px;
  }

  .content h1 {
    width: 100%;
    max-width: none;
    margin: 0 auto 20px;
    text-align: center;
    font-size: 42px;
    line-height: 1.05;
    letter-spacing: 10px;
  }

  .content p {
    max-width: 480px;
    margin: 0 auto 32px;
    text-align: center;
    font-size: 14px;
    line-height: 1.65;
  }

  .content form {
    width: 100%;
    max-width: 480px;
    height: 48px;
    margin: 0 auto;
  }

  .content input {
    height: 48px;
    padding: 0 88px 0 24px;
  }

  .content button {
    width: 64px;
    height: 48px;
  }
}

HTML
<body>
<main class="container">
<!--Left Section-->
<section class="content">
<header>
<img src="images/logo.svg" alt="Apparel-logo"><br>
</header>
<h1>We're<br>coming soon</h1>

<p>Hello fellow shoppers! We're currently building our new fashion store. 
  Add your email below to stay up-to-date with announcements and our launch deals.</p>
<form>
  <label for="Email Address">Email Address</label>
  <input type="email" id="email" placeholder="Email Address"required>
  <button type="submit"><span><img src="images/icon-arrow.svg"></span></button>
</form>
</section>

<!---Right Side-->
<section class="hero-image">
<picture>
  <!-- image setting for mobile screen size-->
<source media="(max-width: 600px)" srcset="images/hero-mobile.jpg">
<!--image setting for desktop screen sizes-->
<img src="images/hero-desktop.jpg" alt="Fashion model wearing a stylish outfit">
</picture>
</section>
</main>


</body>


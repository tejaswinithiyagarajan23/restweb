# Ex.07 Restaurant Website
## Date:03-12-2026
## Reg:26000807
## Name:Tejaswini T

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden Restaurant</title>

  <style>
    :root {
      --dark: #26180f;
      --brown: #583821;
      --orange: #e88932;
      --cream: #fff8ee;
      --white: #ffffff;
      --muted: #6f6258;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--cream);
      color: var(--dark);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1100px, 90%);
      margin: 0 auto;
    }

    /* Navigation */
    header {
      background: var(--dark);
      color: var(--white);
    }

    nav {
      min-height: 72px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    .logo {
      color: var(--orange);
      font-size: 1.5rem;
      font-weight: bold;
    }

    .nav-links {
      display: flex;
      gap: 24px;
      list-style: none;
    }

    .nav-links a:hover {
      color: var(--orange);
    }

    /* Hero section */
    .hero {
      min-height: 430px;
      display: grid;
      place-items: center;
      padding: 70px 0;
      color: var(--white);
      text-align: center;
      background:
        linear-gradient(rgb(38 24 15 / 72%), rgb(38 24 15 / 72%)),
        url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1600&q=80")
        center / cover;
    }

    .hero h1 {
      margin-bottom: 14px;
      font-size: clamp(2.4rem, 6vw, 4.3rem);
    }

    .hero p {
      max-width: 620px;
      margin: 0 auto 26px;
      font-size: 1.15rem;
    }

    .button {
      display: inline-block;
      padding: 12px 22px;
      border-radius: 6px;
      background: var(--orange);
      color: var(--dark);
      font-weight: bold;
    }

    .button:hover {
      background: #f5a64f;
    }

    /* Menu section */
    section {
      padding: 64px 0;
    }

    .section-heading {
      margin-bottom: 32px;
      text-align: center;
    }

    .section-heading h2 {
      margin-bottom: 8px;
      font-size: 2rem;
    }

    .section-heading p {
      color: var(--muted);
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .menu-card {
      overflow: hidden;
      border-radius: 10px;
      background: var(--white);
      box-shadow: 0 4px 16px rgb(38 24 15 / 10%);
    }

    .menu-card img {
      display: block;
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .card-content {
      padding: 18px;
    }

    .card-title {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 8px;
    }

    .price {
      color: #a94e15;
      font-weight: bold;
      white-space: nowrap;
    }

    .card-content p {
      color: var(--muted);
    }

    /* Services section */
    .services {
      background: #f4e8d8;
    }

    .service-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      text-align: center;
    }

    .service-card {
      padding: 24px 18px;
      border-radius: 10px;
      background: var(--white);
    }

    .service-card .icon {
      margin-bottom: 10px;
      font-size: 2rem;
    }

    .service-card h3 {
      margin-bottom: 8px;
    }

    .service-card p {
      color: var(--muted);
    }

    /* Contact section and footer */
    .contact {
      text-align: center;
    }

    .contact p {
      margin: 8px 0;
    }

    footer {
      padding: 20px;
      background: var(--dark);
      color: var(--white);
      text-align: center;
    }

    /* Responsive layout */
    @media (max-width: 760px) {
      .menu-grid,
      .service-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      nav {
        flex-direction: column;
        justify-content: center;
        padding: 16px 0;
      }

      .nav-links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 14px;
      }
    }

    @media (max-width: 520px) {
      .menu-grid,
      .service-grid {
        grid-template-columns: 1fr;
      }

      section {
        padding: 48px 0;
      }
    }
  </style>
</head>

<body>
  <header>
    <nav class="container" aria-label="Main navigation">
      <a class="logo" href="#home">Spice Garden</a>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#menu">Menu</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container">
        <h1>Good Food, Great Moments</h1>
        <p>
          Fresh ingredients, favorite recipes, and warm hospitality.
          Join us for a delicious meal at Spice Garden.
        </p>
        <a class="button" href="#menu">Explore Our Menu</a>
      </div>
    </section>

    <section id="menu">
      <div class="container">
        <div class="section-heading">
          <h2>Popular Food Items</h2>
          <p>Made fresh and served with care.</p>
        </div>

        <div class="menu-grid">
          <article class="menu-card">
            <img
              src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=900&q=80"
              alt="Burger served with fresh toppings"
            >
            <div class="card-content">
              <div class="card-title">
                <h3>Garden Burger</h3>
                <span class="price">₹249</span>
              </div>
              <p>Grilled patty, fresh lettuce, tomato, and house sauce.</p>
            </div>
          </article>

          <article class="menu-card">
            <img
              src="https://images.unsplash.com/photo-1579751626657-72bc17010498?auto=format&fit=crop&w=900&q=80"
              alt="Freshly baked pizza with vegetables"
            >
            <div class="card-content">
              <div class="card-title">
                <h3>Farmhouse Pizza</h3>
                <span class="price">₹349</span>
              </div>
              <p>Cheese, bell peppers, onions, and seasonal vegetables.</p>
            </div>
          </article>

          <article class="menu-card">
            <img
              src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=900&q=80"
              alt="Colorful bowl of fresh salad"
            >
            <div class="card-content">
              <div class="card-title">
                <h3>Harvest Salad</h3>
                <span class="price">₹199</span>
              </div>
              <p>Crisp greens, fresh vegetables, and a light dressing.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="services" id="services">
      <div class="container">
        <div class="section-heading">
          <h2>Our Services</h2>
          <p>Enjoy your meal the way you like it.</p>
        </div>

        <div class="service-grid">
          <article class="service-card">
            <div class="icon" aria-hidden="true">🍽️</div>
            <h3>Dine In</h3>
            <p>Relax and enjoy a freshly prepared meal in our restaurant.</p>
          </article>

          <article class="service-card">
            <div class="icon" aria-hidden="true">🛍️</div>
            <h3>Takeaway</h3>
            <p>Pick up your order and enjoy it wherever you like.</p>
          </article>

          <article class="service-card">
            <div class="icon" aria-hidden="true">🚚</div>
            <h3>Home Delivery</h3>
            <p>Get your favorite dishes delivered to your doorstep.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="contact" id="contact">
      <div class="container">
        <div class="section-heading">
          <h2>Visit Us</h2>
          <p>We look forward to serving you.</p>
        </div>
        <p><strong>Address:</strong> 24 Market Road, Your City</p>
        <p><strong>Hours:</strong> Monday–Sunday, 11:00 AM–10:00 PM</p>
        <p><strong>Phone:</strong> +91 98765 43210</p>
      </div>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Spice Garden Restaurant. All rights reserved.</p>
  </footer>
</body>
</html>
```
## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

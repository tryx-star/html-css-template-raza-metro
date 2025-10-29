# html-css-template-raza-metro
A modern and responsive metro ticket booking homepage built using HTML and CSS.

<!--html code in detail-->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Raza Store</title>

  <!-- External CSS file linked -->
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Navbar: contains logo, search bar and menu links -->
  <section class="container">
    <div class="navbar">
      <div class="nav-logo">Raza</div>

      <div class="nav-links">
        <input type="text" placeholder="Search please">  <!-- Search input -->
        <a href="#">Cart</a>
        <a href="#">Contact</a>
        <a href="#">Product</a>
        <a href="#">Today's Deal</a>
      </div>
    </div>
  </section>

  <!-- Hero section: main banner image -->
  <div class="hero">
    <img src="https://images.unsplash.com/photo-1612899329603-a3ce066fca6f?auto=format&fit=crop&q=80&w=1200" alt="metro">
  </div>

  <!-- Page heading -->
  <header>
    <h1>Metroes</h1>
  </header>

  <!-- Product section: shows different metro/train cards -->
  <section class="cart">

    <!-- Single product card -->
    <div class="box">
      <img src="https://images.unsplash.com/photo-1514337224818-9787cf717f2a?auto=format&fit=crop&q=80&w=600" alt="bullet train">
      <p>Bullet Train</p>
    </div>

    <!-- Single product card -->
    <div class="box">
      <img src="https://media.istockphoto.com/id/1181249621/photo/electric-passenger-train-drives-at-high-speed-among-urban-landscape.webp?a=1&b=1&s=612x612&w=0&k=20&c=FI6w7dIpsZ3SaVphu6JHh7x6ZAMyCb8lJUPM1VUA4cY=" alt="city metro">
      <p>City Metro</p>
    </div>

    <!-- Single product card -->
    <div class="box">
      <img src="https://media.istockphoto.com/id/160820424/photo/trains-in-malmo-station.webp?a=1&b=1&s=612x612&w=0&k=20&c=fPG3j2w79odPTfytJhSC-UcUUD6-Ctzeohp2McE4dts=" alt="train night">
      <p>Night Train</p>
    </div>

    <!-- Single product card -->
    <div class="box">
      <img src="https://media.istockphoto.com/id/1165023052/photo/high-speed-train-for-transportation-business-background.webp?a=1&b=1&s=612x612&w=0&k=20&c=ZdW53mfG1cqGj5-5ulEESjdzXcmat6qhrFkZcy-ZPnQ=" alt="train tunnel">
      <p>Tunnel Express</p>
    </div>
  </section>

</body>
</html>


/*Css In Deatail*/
/* ================================
   🧩 Global Styles
   ================================ */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box; /* Keeps padding & border inside total size */
  font-family: "Poppins", sans-serif; /* Clean modern font */
}

/* ================================
   🌐 Navbar Section
   ================================ */
.container {
  height: 80px;
  background-color: #0084ff; /* Blue navbar background */
  display: flex;
  align-items: center;
  justify-content: center;
}

.navbar {
  width: 100%;
  max-width: 1200px; /* Limits width on large screens */
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}

.nav-logo {
  font-size: 24px;
  font-weight: bold; /* Makes logo text bolder */
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 20px; /* Space between items */
}

/* 🔹 Search input style */
.nav-links input {
  padding: 6px 12px;
  border-radius: 5px;
  border: none;
  outline: none;
  transition: 0.3s; /* Smooth hover effect */
}

.nav-links input:hover {
  border: 2px solid #00c3ff; /* Highlight border on hover */
}

/* 🔹 Navbar links style */
.nav-links a {
  text-decoration: none;
  color: white;
  font-weight: 500;
}

.nav-links a:hover {
  text-decoration: underline; /* Simple hover underline */
}

/* ================================
   🏙️ Hero Section
   ================================ */
.hero {
  height: 450px;
  width: 100%;
}

.hero img {
  height: 100%;
  width: 100%;
  object-fit: cover; /* Keeps image properly cropped */
}

/* ================================
   🧭 Heading Section
   ================================ */
h1 {
  text-align: center;
  margin: 25px 0;
  border: 2px solid transparent;
  transition: 0.3s;
}

h1:hover {
  border: 2px solid #0084ff; /* Adds blue border on hover */
  border-radius: 5px;
}

/* ================================
   🚄 Product Cards Section
   ================================ */
.cart {
  display: flex;
  flex-wrap: wrap; /* Makes cards responsive */
  justify-content: center;
  gap: 25px;
  padding: 20px;
}

.box {
  height: 280px;
  width: 220px;
  background-color: black;
  border-radius: 10px;
  overflow: hidden;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  transition: 0.3s ease; /* Smooth hover animation */
  color: white;
}

.box:hover {
  transform: translateY(-8px); /* Slight lift on hover */
  box-shadow: 0 6px 15px rgba(0,0,0,0.2);
}

.box img {
  height: 220px;
  width: 100%;
  object-fit: cover;
}

/* 🔹 Product name text */
.box p {
  margin-top: 10px;
  font-weight: 500;
  color: #333; /* Dark text color */
}

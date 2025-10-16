<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>QuickDelivery Shop</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f4f4f4; }
    header { background:#2c3e50; color:white; padding:15px; display:flex; justify-content:space-between; align-items:center; }
    header nav a { color:white; margin:0 10px; text-decoration:none; }
    .hero { background:#3498db; color:white; text-align:center; padding:50px 20px; }
    .categories, .products { display:flex; flex-wrap:wrap; justify-content:center; margin:20px 0; }
    .category, .product { background:white; margin:10px; padding:10px; border-radius:5px; text-align:center; width:200px; box-shadow:0 0 5px rgba(0,0,0,0.2); }
    .product img { width:100%; height:150px; object-fit:cover; }
    button { background:#2ecc71; color:white; border:none; padding:8px 12px; margin-top:5px; cursor:pointer; border-radius:3px; }
    button:hover { background:#27ae60; }
    footer { background:#2c3e50; color:white; text-align:center; padding:15px; margin-top:20px; }
    #cart { position:fixed; top:80px; right:20px; background:white; padding:10px; border-radius:5px; box-shadow:0 0 5px rgba(0,0,0,0.3); width:250px; }
    #cart h3 { margin-top:0; }
    #paypal-button-container { margin-top:10px; }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">QuickDelivery</div>
    <nav>
      <a href="#">Home</a>
      <a href="#">Products</a>
      <a href="#">Contact</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <div class="hero">
    <h1>Fast Delivery, Quality Products</h1>
    <p>Clothes, Electronics, Shoes, Sports Items</p>
  </div>

  <!-- Categories -->
  <div class="categories">
    <div class="category">Clothes</div>
    <div class="category">Electronics</div>
    <div class="category">Shoes</div>
    <div class="category">Sports</div>
  </div>

  <!-- Products -->
  <div class="products" id="product-list">
    <div class="product">
      <img src="images/tshirt.jpg" alt="T-Shirt">
      <h4>T-Shirt</h4>
      <p>$15</p>
      <button onclick="addToCart('T-Shirt',15)">Add to Cart</button>
    </div>
    <div class="product">
      <img src="images/headphones.jpg" alt="Headphones">
      <h4>Headphones</h4>
      <p>$40</p>
      <button onclick="addToCart('Headphones',40)">Add to Cart</button>
    </div>
    <div class="product">
      <img src="images/shoes.jpg" alt="Shoes">
      <h4>Shoes</h4>
      <p>$60</p>
      <button onclick="addToCart('Shoes',60)">Add to Cart</button>
    </div>
    <div class="product">
      <img src="images/basketball.jpg" alt="Basketball">
      <h4>Basketball</h4>
      <p>$25</p>
      <button onclick="addToCart('Basketball',25)">Add to Cart</button>
    </div>
  </div>

  <!-- Cart -->
  <div id="cart">
    <h3>Cart</h3>
    <ul id="cart-items"></ul>
    <p>Total: $<span id="total">0</span></p>
    <div id="paypal-button-container"></div>
  </div>

  <!-- Footer -->
  <footer>
    &copy; 2025 QuickDelivery | Contact: info@quickdelivery.com
  </footer>

  <!-- JS -->
  <script src="https://www.paypal.com/sdk/js?client-id=YOUR_SANDBOX_CLIENT_ID&currency=USD"></script>
  <script>
    let cart = [];
    function addToCart(name, price){
      cart.push({name, price});
      renderCart();
    }

    function renderCart(){
      const cartItems = document.getElementById('cart-items');
      const totalEl = document.getElementById('total');
      cartItems.innerHTML = '';
      let total = 0;
      cart.forEach(item => {
        total += item.price;
        const li = document.createElement('li');
        li.textContent = item.name + ' - $' + item.price;
        cartItems.appendChild(li);
      });
      totalEl.textContent = total;

      // Render PayPal button
      if(cart.length > 0){
        paypal.Buttons({
          createOrder: function(data, actions) {
            return actions.order.create({
              purchase_units: [{
                amount: { value: total.toFixed(2) }
              }]
            });
          },
          onApprove: function(data, actions) {
            return actions.order.capture().then(function(details) {
              alert('Payment completed by ' + details.payer.name.given_name + '! Total: $' + total.toFixed(2));
              cart = [];
              renderCart();
            });
          }
        }).render('#paypal-button-container');
      } else {
        document.getElementById('paypal-button-container').innerHTML = '';
      }
    }
  </script>

</body>
</html>

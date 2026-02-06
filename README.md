<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <title>SHAN – FAGO | Quà tặng cao cấp từ Trà & Rượu Hà Giang</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="SHAN – FAGO: Trà Shan Tuyết cổ thụ & Rượu Tam Giác Mạch Hà Giang — quà tặng văn hóa, sản xuất thủ công, truy xuất QR." />
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600&family=Playfair+Display:ital,wght@0,700;1,400&display=swap" rel="stylesheet">

  <style>
    :root{
      --gold:#b08d57;
      --text:#111;
      --muted:#6b6b6b;
      --bg:#ffffff;
      --card-bg:#ffffff;
      --border:#ececec;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:"Montserrat",system-ui,Arial,sans-serif;
      background:var(--bg);
      color:var(--text);
      line-height:1.6;
      -webkit-font-smoothing:antialiased;
    }

    /* HEADER: dùng ảnh làm background, có overlay để chữ luôn nhìn rõ */
    header{
      position:relative;
      min-height:56vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      padding:48px 8%;
      color:#fff;
      overflow:hidden;
    }
    header::before{
      content:"";
      position:absolute;
      inset:0;
      background-image: url('assets/DSCF5776.JPG');
      background-size:cover;
      background-position:center;
      filter:brightness(0.8) contrast(0.95);
      z-index:0;
    }
    /* overlay gradient mượt để chữ khác nền */
    header::after{
      content:"";
      position:absolute;
      inset:0;
      background: linear-gradient(180deg, rgba(0,0,0,0.35) 0%, rgba(0,0,0,0.25) 30%, rgba(255,255,255,0.00) 60%);
      z-index:1;
      pointer-events:none;
    }
    header .hero{
      position:relative;
      z-index:2;
      max-width:1000px;
      width:100%;
    }
    header h1{
      margin:0;
      font-family:'Playfair Display',serif;
      font-size:44px;
      letter-spacing:2px;
      color:#fff;
      text-shadow:0 6px 22px rgba(0,0,0,0.45);
    }
    header p{
      margin:12px auto 0;
      color:rgba(255,255,255,0.92);
      font-size:18px;
      max-width:760px;
      text-shadow:0 4px 12px rgba(0,0,0,0.35);
    }

    /* main sections */
    section{
      padding:56px 8%;
      border-top:1px solid var(--border);
    }
    h2{
      font-family:'Playfair Display',serif;
      font-size:28px;
      margin:0 0 12px;
      color:var(--text);
      text-align:center;
    }
    p.lead{
      margin:0 auto 26px;
      text-align:center;
      color:var(--muted);
      max-width:860px;
      font-size:16.5px;
    }

    .grid{
      display:grid;
      gap:20px;
      grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
      margin-top:20px;
    }

    .card{
      background:var(--card-bg);
      border:1px solid var(--border);
      border-radius:10px;
padding:16px;
      box-shadow:0 8px 20px rgba(0,0,0,0.04);
      display:flex;
      flex-direction:column;
      gap:12px;
    }

    .product-img{
      width:100%;
      height:200px;
      object-fit:cover;
      border-radius:8px;
      border:1px solid #f2f2f2;
      background:#fafafa;
    }

    .product-head{
      display:flex;
      justify-content:space-between;
      gap:12px;
      align-items:flex-start;
    }
    .prod-title{ font-size:18px; font-weight:600; margin:0; color:var(--text); }
    .prod-desc{ margin:6px 0 0; color:var(--muted); font-size:15px; }

    .price{ color:var(--gold); font-weight:700; font-size:15px; }

    .product-meta{ display:flex; justify-content:space-between; align-items:center; gap:12px; margin-top:auto; }
    .meta-left{ display:flex; flex-direction:column; gap:6px; }
    .label{ font-size:13px; color:var(--muted); }

    .qr{ width:88px; height:88px; object-fit:contain; border-radius:6px; border:1px solid var(--border); padding:6px; background:#fff; }

    footer{
      padding:28px 8%;
      text-align:center;
      font-size:14px;
      color:var(--muted);
      border-top:1px solid var(--border);
    }

    /* responsive */
    @media (max-width:760px){
      header{ padding:32px 6%; min-height:44vh; }
      header h1{ font-size:30px; }
      header p{ font-size:16px; }
      .product-img{ height:150px; }
      .qr{ width:68px; height:68px; }
    }
  </style>
</head>
<body>

  <header role="banner" aria-label="Shan Fago header">
    <div class="hero">
      <h1>SHAN – FAGO</h1>
      <p>Tinh hoa quà tặng Việt — Trà Shan Tuyết cổ thụ &amp; Rượu Tam Giác Mạch Hà Giang. Sản xuất thủ công, truy xuất QR, thiết kế sang trọng.</p>
    </div>
  </header>

  <main>
    <section aria-labelledby="products">
      <h2 id="products">Danh mục sản phẩm</h2>
      <p class="lead">Mỗi sản phẩm hiển thị ảnh thật (không chứa hình người hái chè) và mã QR truy xuất nguồn gốc — giúp khách hàng kiểm chứng và yên tâm.</p>

      <div class="grid">
        <article class="card" aria-labelledby="tea-title">
          <img src="/assets/DSCF5776.JPG" alt="Trà Shan Tuyết - Shan Fago" class="product-img" />
          <div class="product-head">
            <div>
              <h3 id="tea-title" class="prod-title">🍃 Trà Shan Tuyết Cổ Thụ</h3>
              <p class="prod-desc">Thu hái chọn lọc, chế biến thủ công — hương thanh, hậu ngọt, đóng gói sang trọng phù hợp quà tặng.</p>
            </div>
            <div class="price">~1.800.000 VNĐ</div>
          </div>

          <div class="product-meta">
            <div class="meta-left">
              <div class="label">Truy xuất nguồn gốc: QR đi kèm</div>
              <div class="label">Hương vị: Chát nhẹ — Hậu ngọt</div>
            </div>
<img src="assets/qr-tea.jpg" alt="QR Trà Shan Tuyết" class="qr" />
          </div>
        </article>

        <article class="card" aria-labelledby="rum-title">
          <img src="assets/r.jpg" alt="Rượu Tam Giác Mạch - Shan Fago" class="product-img" />
          <div class="product-head">
            <div>
              <h3 id="rum-title" class="prod-title">🍶 Rượu Tam Giác Mạch</h3>
              <p class="prod-desc">Rượu nấu thủ công, lên men tự nhiên, phiên bản Premium & Standard — phù hợp nhà hàng và quà tặng doanh nghiệp.</p>
            </div>
            <div class="price">450.000 – 1.500.000 VNĐ</div>
          </div>

          <div class="product-meta">
            <div class="meta-left">
              <div class="label">Quy trình: Lên men tự nhiên — ủ kỹ</div>
              <div class="label">Dung tích: nhiều lựa chọn</div>
            </div>
            <img src="assets/qr-tea.jpg" alt="QR Rượu Tam Giác Mạch" class="qr" />
          </div>
        </article>

        <div class="card">
          <h3 class="prod-title">🎁 Combo Quà Tặng Cao Cấp</h3>
          <p class="prod-desc">Gộp trà + rượu trong hộp thiết kế, in logo & thông điệp doanh nghiệp. Sản xuất theo đơn — phù hợp quà Tết & đối tác.</p>
          <div style="display:flex;justify-content:space-between;align-items:center;margin-top:12px">
            <div class="label">Tùy chỉnh bao bì & số lượng</div>
            <div class="price">Giá: 3.500.000 VNĐ</div>
          </div>
        </div>
      </div>
    </section>

    <section aria-labelledby="values">
      <h2 id="values">Giá trị khác biệt</h2>
      <p class="lead">Nguyên liệu vùng cao Hà Giang • Sản xuất thủ công • Truy xuất nguồn gốc QR • Gắn với văn hóa & trách nhiệm xã hội</p>

      <div class="grid" style="margin-top:12px">
        <div class="card">Nguyên liệu vùng cao Hà Giang</div>
        <div class="card">Sản xuất thủ công – kiểm soát chất lượng</div>
        <div class="card">Truy xuất nguồn gốc QR</div>
        <div class="card">Thiết kế sang trọng – quà tặng cao cấp</div>
        <div class="card">Phù hợp B2B & khách hàng VIP</div>
        <div class="card">Phiên bản giới hạn cho khách VIP</div>
      </div>
    </section>

    <section aria-labelledby="contact">
      <h2 id="contact">Liên hệ</h2>
      <p class="lead">📞 Hotline: <strong style="color:var(--gold)">0337 039 881</strong> • 📧 Email: <strong style="color:var(--gold)">phanthitinh022@gmail.com</strong></p>
      <p style="text-align:center;color:var(--muted)">Địa chỉ: Học viện Phụ nữ Việt Nam</p>
    </section>
  </main>

  <footer role="contentinfo">© 2026 SHAN – FAGO | Quà tặng văn hóa Việt Nam</footer>

</body>
</html>

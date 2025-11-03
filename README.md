<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>رخام وسيراميك — معرض وتصميم مطابخ</title>
  <style>
    :root{--accent:#0b7a5f;--bg:#f7f7f8}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;direction:rtl;margin:0;background:var(--bg);color:#111}
    header{background:#fff;padding:14px 16px;box-shadow:0 1px 6px rgba(0,0,0,.06);display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{font-weight:700;font-size:18px}
    .call-btn{background:var(--accent);color:#fff;padding:10px 14px;border-radius:8px;text-decoration:none;font-weight:600}
    .hero{background-image:url('images/hero.jpg');background-size:cover;background-position:center;height:240px;display:flex;align-items:center;justify-content:center}
    .hero .overlay{background:rgba(0,0,0,.35);padding:20px;border-radius:8px;color:#fff;text-align:center}
    main{max-width:1000px;margin:18px auto;padding:0 14px}
    h2{margin:12px 0 8px}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    .card{background:#fff;padding:10px;border-radius:8px;box-shadow:0 1px 4px rgba(0,0,0,.05)}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:6px}
    .price{font-weight:700;margin-top:8px;color:var(--accent)}
    .cta-row{display:flex;gap:10px;flex-wrap:wrap;margin:12px 0}
    .whatsapp{background:#25D366;color:#fff;padding:10px 12px;border-radius:8px;text-decoration:none;font-weight:700}
    footer{padding:14px;text-align:center;color:#555;font-size:14px}
    /* responsive */
    @media (max-width:700px){
      .grid{grid-template-columns:1fr}
      .hero{height:200px}
      header{flex-direction:column;align-items:flex-start;gap:8px}
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">معرض الرخام &amp; تصميم المطابخ</div>
    <div style="display:flex;gap:10px;align-items:center">
      <!-- ضع رقمك بصيغة tel: -->
      <a class="call-btn" href="tel:+9665XXXXXXXX">اتصل الآن</a>
      <!-- رابط واتساب: استبدل الرقم بدون + أو رموز -->
      <a class="whatsapp" href="https://wa.me/9665XXXXXXXX?text=مرحباً%20أحب%20استفسر%20عن%20الرخام" target="_blank" rel="noopener">رسالة واتساب</a>
    </div>
  </header>

  <section class="hero" aria-label="بانر">
    <div class="overlay">
      <h1 style="margin:0;font-size:22px">أفضل أنواع الرخام والسيراميك — جملة وتجزئة</h1>
      <p style="margin:6px 0 0">تصاميم مطابخ مخصصة وتركيب احترافي — للطلبات والاستفسار اضغط واتساب</p>
      <div style="margin-top:10px">
        <a class="whatsapp" href="https://wa.me/9665XXXXXXXX?text=مرحباً%20أود%20معرفة%20الأسعار" target="_blank" rel="noopener">اسأل عن الأسعار</a>
      </div>
    </div>
  </section>

  <main>
    <h2>المنتجات</h2>
    <div class="grid">
      <!-- Item 1 -->
      <div class="card">
        <img src="images/stone1.jpg" alt="رخام أبيض كلاسيكي">
        <div style="padding:6px 0">
          <div style="font-weight:700">رخام أبيض كلاسيكي</div>
          <div style="font-size:13px;color:#666">السماكة: 2 سم — المقاس: 60x60 سم</div>
          <div class="price">سعر تقريبي: 80-150 ريال/م2 (حسب الكمية)</div>
        </div>
      </div>
      <!-- Item 2 -->
      <div class="card">
        <img src="images/ceramic1.jpg" alt="سيراميك مودرن">
        <div style="padding:6px 0">
          <div style="font-weight:700">سيراميك مودرن</div>
          <div style="font-size:13px;color:#666">مقاوم للانزلاق — مناسب للمطابخ</div>
          <div class="price">سعر تقريبي: 25-45 ريال/م2</div>
        </div>
      </div>
      <!-- أضف المزيد بنفس النمط -->
    </div>

    <h2>خدمات التصميم والتركيب</h2>
    <div class="card" style="margin-bottom:12px">
      <p style="margin:6px 0">نقدم تصميم مطابخ حسب المساحة والرغبة + تنفيذ وتركيب احترافي. خطوات العمل:</p>
      <ol style="margin:6px 0 0 18px">
        <li>الاتصال أو إرسال صور المساحة عبر واتساب</li>
        <li>استلام قياسات مبدئية وتحديد نوع المواد</li>
        <li>عرض تصميم مقترح وسعر تقديري</li>
        <li>اتفاق وتنفيذ وتسليم</li>
      </ol>
    </div>

    <h2>تواصل معنا</h2>
    <div class="card">
      <p style="margin:6px 0">أوقات العمل: السبت - الخميس 9ص - 7م</p>
      <div class="cta-row">
        <a class="call-btn" href="tel:+9665XXXXXXXX">اتصال مباشر</a>
        <a class="whatsapp" href="https://wa.me/9665XXXXXXXX?text=أريد%20معرفة%20الأسعار%20ومقاسات" target="_blank" rel="noopener">رسالة واتساب</a>
      </div>
      <p style="margin:6px 0;color:#666">ملاحظة: الأسعار المذكورة تقديرية وتعتمد على الكمية والنقل والتركيب.</p>
    </div>
  </main>

  <footer>
    العمل داخل المملكة العربية السعودية — التدفق: مخزننا بالجملة متاح للتفتيش — للتواصل: <strong>+966 5XXXXXXXX</strong>
  </footer>
</body>
</html>

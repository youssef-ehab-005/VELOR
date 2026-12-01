# VELOR — Cosmetics & Beauty Store (متجر مستحضرات تجميل)

متجر إلكتروني متكامل لبراند مستحضرات التجميل والعناية بالبشرة والشعر والعطور **VELOR Cosmetics**، يدعم اللغة العربية بالكامل مع لوحة تحكم (Admin Panel) لإدارة المنتجات والأقسام والسلايدر الرئيسي والطلبات عبر Firebase وواتساب.

---

## هيكل الملفات المهمة فقط (Clean Project Structure)
تم تنظيف المشروع وحذف الملفات المكررة وغير المستخدمة (`style.css`، `script.js`، `logo.jpg`)، ليحتوي المجلد على الملفات الأساسية الجاهزة للرفع والربط مباشرة:

```text
VELOR-cosmetics/
├── index.html                 # الواجهة الرئيسية للمتجر + لوحة التحكم (Admin)
├── styles.css                 # التنسيقات الكاملة المتجاوبة (Responsive RTL)
├── app.js                     # منطق المتجر، السلة، الطلبات، السلايدر، واستيراد PDF
├── firebase-config.js         # إعدادات ربط مشروع Firebase ورقم الواتساب
├── firebase.json              # إعدادات الاستضافة وقواعد Firestore
├── firestore.rules            # قواعد أمان قاعدة البيانات (Security Rules)
├── package.json               # تعريف حزمة firebase-admin لتفعيل صلاحيات الأدمن
├── assets/
│   └── logo.jpeg              # شعار براند VELOR
└── scripts/
    └── set-admin-claim.js     # سكريبت منح صلاحية Admin لحساب المدير
```

---

## خطوات البدء من الصفر (ربط Firebase وتشغيل المتجر)

### 1) إنشاء مشروع Firebase جديد
1. ادخل إلى [Firebase Console](https://console.firebase.google.com/) وأنشئ مشروعاً جديداً باسم **VELOR-Cosmetics**.
2. من الصفحة الرئيسية للمشروع، اضغط على إضافة تطبيق ويب (**Web App `</>`**)، وانسخ كود `firebaseConfig`.
3. افتح ملف `firebase-config.js` والصق بيانات مشروعك مكان القيم الافتراضية، وحدّث رقم الواتساب `defaultWhatsAppNumber` بصيغة دولية بدون `+` (مثال: `201012345678`).

### 2) تفعيل تسجيل الدخول (Authentication)
1. من القائمة الجانبية اختر **Build → Authentication → Sign-in method**.
2. فعّل خيار **Email/Password**.
3. من تبويب **Users** اضغط **Add user** وأضف بريدك الإلكتروني وكلمة المرور الخاصة بلوحة التحكم، ثم انسخ الـ **User UID**.

### 3) إنشاء قاعدة البيانات (Firestore Database)
1. اختر **Build → Firestore Database → Create database**.
2. من تبويب **Rules** انسخ محتوى ملف `firestore.rules` الموجود في المشروع واضغط **Publish**.

### 4) منح صلاحية المدير (Admin Claim)
1. من إعدادات المشروع في Firebase (**Project Settings → Service accounts**)، اضغط **Generate new private key** واحفظ الملف باسم `serviceAccountKey.json` داخل مجلد `scripts/`.
2. شغّل الأوامر التالية في التيرمينال:
```bash
npm install
node scripts/set-admin-claim.js YOUR_ADMIN_UID
```
*(تأكد من عدم رفع ملف `serviceAccountKey.json` على GitHub أو الاستضافة العامة).*

### 5) التشغيل المحلي أو الرفع على الاستضافة
- للتجربة محلياً:
```bash
python3 -m http.server 8080
```
ثم افتح المتصفح على `http://localhost:8080` (وللدخول للوحة التحكم افتح `http://localhost:8080/#admin`).
- للرفع على **Firebase Hosting** أو **Vercel** أو **Netlify**: ارفع محتويات مجلد `VELOR-cosmetics` مباشرة.

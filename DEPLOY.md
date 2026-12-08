# دليل النشر والتشغيل — تطبيق MTI (الفقه والعقيدة)

اتبع هذه الخطوات بالترتيب للنشر الأول (تستغرق نحو 10 دقائق):

## 1. إنشاء جدول البيانات واستيراد المحتوى
1. افتح Google Drive وأنشئ جدول بيانات جديد باسم **MTI** (واتركه خاصًا بك وحدك — لا تشاركه مع أحد).
2. من قائمة **File → Import → Upload** ارفع الملف `content/out/workbook.xlsx` واختر **Replace spreadsheet**.
   - ستجد جميع أوراق المحتوى جاهزة ومملوءة بـ 22 درسًا (14 فقه + 8 عقيدة) و729 سؤالًا و22 مشجرة و4 مخططات، بينما ورقة `الطلاب` فارغة وجاهزة لإدخال طلابك.

## 2. تركيب الخادم الخلفي (Google Apps Script)
1. من جدول البيانات افتح **Extensions → Apps Script**.
2. استبدل محتوى `Code.gs` بالكامل بمحتوى الملف `gas/Code.gs`.
3. اضغط **+** بجانب Files وأضف ملف HTML باسم **`Index`** (بحرف I كبير) والصق فيه محتوى `gas/Index.html`.
4. من **Project Settings** فعّل خيار **Show "appsscript.json" manifest file in editor**، ثم ضع فيه:
```json
{
  "timeZone": "Africa/Cairo",
  "runtimeVersion": "V8",
  "exceptionLogging": "STACKDRIVER",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "ANYONE_ANONYMOUS"
  }
}
```
5. احفظ المشروع (`Ctrl+S`).

## 3. الإعداد وتعيين الرقم السري للأستاذ
1. أعد تحميل صفحة جدول البيانات في Google Sheets، ستظهر قائمة علوية باسم **MTI**.
2. اختر **MTI → إعداد** (امنح الصلاحية لمرة واحدة).
3. اختر **MTI → تعيين رقم الأستاذ** وأدخل رقمًا سريًا قويًا من **6 إلى 8 أرقام** (يمكنك تغييره لاحقًا في أي وقت من نفس القائمة).
4. اختر **MTI → فحص بنك الأسئلة** (يجب أن يظهر 0 أخطاء)، ثم **MTI → تحديث المحتوى**.

## 4. إضافة الطلاب وتوليد الأرقام السرية الافتراضية
- **الخيار أ (من الشيت):** الصق أرقام الجلوس والأسماء وأرقام الهواتف في ورقة `الطلاب` ثم اختر **MTI → توليد الأرقام السرية** لتوليد رقم سري فريد تلقائي لكل طالب.
- **الخيار ب (من واجهة الأستاذ):** اتركها فارغة وأضف الطلاب من تبويب **الطلاب → إضافة طالب / إضافة مجموعة** داخل التطبيق.

## 5. نشر Web App وربط GitHub Pages
1. في Apps Script اختر **Deploy → New deployment → Web app**:
   - **Execute as:** Me
   - **Who has access:** Anyone
   - اضغط **Deploy** وانسخ رابط `/exec`.
2. أنشئ مستودع GitHub عامًا وارفع إليه ملفات الواجهة (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`، ويمكن رفع `README.md` و`DEPLOY.md` دون أي بيانات طلاب).
3. في السطر الأول من `<script>` داخل `index.html` ضع رابط الخادم:
   ```js
   const API_URL = 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec';
   ```
4. فعّل **Settings → Pages → Branch: main / root**، وانسخ رابط GitHub Pages وضعه في ورقة `الإعدادات` أمام المفتاح `app_url`، ثم شغّل **MTI → تحديث المحتوى**.

## 6. تحديث التطبيق لاحقًا (مهم جدًا)
عند أي تحديث مستقبلي لـ `Code.gs` أو `Index.html`:
- استخدم **Deploy → Manage deployments → أيقونة القلم ✏️ → Version: New version → Deploy** ليبقى رابط `/exec` ثابتًا دون تغيير. لا تنشئ New deployment أبدًا عند التحديث.

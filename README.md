# tarukr — เรียนเกาหลี 6 เดือน

เว็บ: https://taruuwu8-wq.github.io/tarukr/ (GitHub Pages, อัปเดตอัตโนมัติเมื่อ push เข้า main)
ข้อมูลผู้ใช้: Firebase Auth (อีเมล) + Firestore

เว็บแอปเรียนภาษาเกาหลี 120 บท (24 สัปดาห์ จ.–ศ.) พร้อมการ์ดคำศัพท์ ฝึกฟัง ฝึกพิมพ์ สมุดข้อผิด และซิงก์ผ่าน Firebase
เป็นเว็บแบบ static ล้วน ไม่มี backend ความคืบหน้าเก็บใน localStorage ของเบราว์เซอร์

## โครงสร้าง
```
public/
  index.html      แอปทั้งหมด (UI + logic)
  data/m1.js–m6.js  เนื้อหา 1 ไฟล์ต่อ 1 เดือน (4 สัปดาห์)
  firebase-config.js  ค่า config ของ Firebase (ใส่เอง)
firebase.json     ตั้งค่า Hosting + Firestore rules
firestore.rules   สิทธิ์เข้าถึงข้อมูล (เจ้าของเท่านั้น)
```

## รูปแบบไฟล์เนื้อหา (data/m*.js)
| บรรทัดขึ้นต้นด้วย | ความหมาย |
|---|---|
| `# 2 \| ชื่อสัปดาห์` | สัปดาห์ |
| `@ 2-1 \| ชื่อบท` | บท (สัปดาห์-วัน) |
| `G ข้อความ` | ไวยากรณ์ (ใช้ `**ตัวหนา**` ได้) |
| `E เกาหลี = ไทย` | ประโยคตัวอย่าง |
| `P เกาหลี = ไทย` | บรรทัดของบทอ่าน |
| `X c คำถาม \|\| คำตอบถูก \|\| ตัวลวง \|\| ...` | ข้อเลือกตอบ (ตัวเลือกแรกคือคำตอบที่ถูก) |
| `X k โจทย์ภาษาไทย \|\| เฉลย \|\| เฉลยอื่นที่รับได้` | ข้อพิมพ์ภาษาเกาหลี |
| `V คำ=ความหมาย; คำ=ความหมาย` | คำศัพท์ |

## ลองรันในเครื่อง
```bash
npx serve public
# หรือ
python3 -m http.server -d public 8000
```

## ขึ้น Git
```bash
git init
git add .
git commit -m "Korean course app"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

## ตั้งค่า Firebase (ล็อกอินอีเมล + ซิงก์)
1. สร้างโปรเจกต์ที่ https://console.firebase.google.com
2. **Authentication** → Get started → Sign-in method → เปิด **Email/Password**
3. **Firestore Database** → Create database (เลือก region เช่น asia-southeast1) → production mode
4. **Project settings** → Your apps → เพิ่ม **Web app** (</>) → คัดลอกค่า config มาใส่ `public/firebase-config.js` (apiKey, authDomain, projectId, appId)
5. หลัง deploy แล้ว ถ้าใช้โดเมนอื่นนอกจาก *.web.app / *.firebaseapp.com ให้เพิ่มโดเมนใน Authentication → Settings → Authorized domains

ข้อมูลแต่ละคนเก็บที่ `users/{uid}` (ฟิลด์ `data` เป็น JSON) และ `firestore.rules` อนุญาตให้อ่าน/เขียนได้เฉพาะเจ้าของบัญชี
ถ้ายังไม่ใส่ config แอปก็ใช้ได้ปกติ แค่เก็บข้อมูลในเครื่องอย่างเดียว

## Deploy
- **เว็บ:** GitHub Pages ผ่าน `.github/workflows/pages.yml` — push เข้า `main` แล้วเว็บอัปเดตเอง (Settings → Pages → Source: GitHub Actions)
- **Firebase:** ใช้แค่ Auth + Firestore ไม่ต้อง deploy hosting
  - Authentication → Settings → Authorized domains → เพิ่ม `taruuwu8-wq.github.io`
  - ถ้าแก้ `firestore.rules` ให้ก๊อปไปวางใน Console → Firestore → Rules (หรือ `firebase deploy --only firestore:rules`)

## หมายเหตุ
- เสียงอ่านใช้ Web Speech API (เสียงเกาหลีของเครื่อง) บน iPhone ใช้ได้ใน Safari
- ข้อมูลอยู่ในเบราว์เซอร์เครื่องเดียว ใช้หน้า "แผน" → สำรอง / ย้ายข้อมูล เพื่อย้ายเครื่อง
- iPhone: เปิดใน Safari → แชร์ → เพิ่มไปยังหน้าจอโฮม เพื่อใช้เหมือนแอป

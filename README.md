# 🤖 Article Analyzer Web App

เว็บแอพวิเคราะห์บทความตาม Meta Policy ใช้ผ่านเบราว์เซอร์ได้ทันที

## ✨ ฟีเจอร์

- 🌐 **ใช้ผ่านเบราว์เซอร์** ไม่ต้องลงโปรแกรม
- 📱 **รองรับมือถือ/แท็บเล็ต/คอม**
- 🔑 **เพื่อนใส่ API Key ของตัวเอง** — quota ไม่ปนกัน
- 🔒 **ปลอดภัย** API Key ไม่ถูกเก็บไว้
- ⚡ **ฟรี 100%** ไม่มีค่าใช้จ่าย

---

## 🚀 วิธีใช้งาน 3 ขั้นตอน (สำหรับเพื่อน)

1. **เปิดลิงก์เว็บแอพ** (ที่คุณส่งให้)
2. **ใส่ Groq API Key** ในแถบด้านซ้าย
3. **วางบทความ** → กด "วิเคราะห์" → ดูผลทันที!

---

## 📦 วิธี Deploy บน Streamlit Cloud (ฟรี!)

### 🎯 สิ่งที่ต้องเตรียม
- ✅ บัญชี GitHub (ฟรี — สมัครที่ github.com)
- ✅ บัญชี Streamlit Cloud (ฟรี — สมัครที่ share.streamlit.io)

### 📋 ขั้นตอน

#### Step 1: สมัคร GitHub
- ไปที่ **https://github.com**
- คลิก **Sign up** → กรอก email + รหัสผ่าน
- ยืนยัน email

#### Step 2: สร้าง Repository ใหม่
- หลังเข้าระบบ คลิกปุ่ม **+** มุมขวาบน → **New repository**
- ตั้งชื่อ: `article-analyzer`
- เลือก **Public** (ต้อง public ถึงจะ deploy ฟรีได้)
- กด **Create repository**

#### Step 3: อัปโหลดไฟล์
มี 2 วิธี:

**วิธี A: อัปโหลดผ่านเว็บ (ง่ายสุด)**
- ในหน้า repo ที่เพิ่งสร้าง คลิก **uploading an existing file**
- ลากไฟล์ทั้งหมดในโฟลเดอร์นี้เข้าไป:
  - `app.py`
  - `requirements.txt`
  - `README.md`
- กด **Commit changes**

**วิธี B: ใช้ Git command (สำหรับคนคุ้นเคย)**
```bash
git clone https://github.com/YOUR_USERNAME/article-analyzer.git
cd article-analyzer
# คัดลอกไฟล์ทั้งหมดมาที่นี่
git add .
git commit -m "Initial commit"
git push
```

#### Step 4: Deploy บน Streamlit Cloud
- ไปที่ **https://share.streamlit.io**
- กด **Continue with GitHub** → ยินยอมให้เข้าถึง repo
- กดปุ่ม **New app** (มุมขวาบน)
- กรอก:
  - **Repository:** `YOUR_USERNAME/article-analyzer`
  - **Branch:** `main`
  - **Main file path:** `app.py`
- กด **Deploy!**
- รอ 2-3 นาที — Streamlit จะติดตั้ง packages และ deploy

#### Step 5: ได้ลิงก์เว็บแอพ!
- หลัง deploy เสร็จ จะได้ลิงก์ประมาณ:
  ```
  https://article-analyzer-xxx.streamlit.app
  ```
- คัดลอกลิงก์นี้ → ส่งให้เพื่อน → ใช้งานได้เลย!

---

## 🧪 ทดสอบในเครื่องตัวเองก่อน Deploy (ทางเลือก)

ถ้าอยากทดสอบในเครื่องก่อน:

```bash
# ติดตั้ง Streamlit
pip install -r requirements.txt

# รันเว็บแอพ
streamlit run app.py
```

จะเปิดเว็บที่ `http://localhost:8501` ทดสอบได้เลย

---

## 🔧 ปรับแต่งเพิ่มเติม

### เปลี่ยน System Prompt
แก้ในไฟล์ `app.py` หาตัวแปร `SYSTEM_PROMPT` แล้วแก้ตามต้องการ

### เปลี่ยน Theme/สี
สร้างไฟล์ `.streamlit/config.toml`:
```toml
[theme]
primaryColor = "#FF4B4B"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F0F2F6"
textColor = "#262730"
```

### จำกัดการเข้าถึง (มี password)
แก้ `app.py` เพิ่มที่ด้านบน:
```python
import streamlit as st

password = st.sidebar.text_input("Password", type="password")
if password != "your_secret_password":
    st.warning("กรุณาใส่รหัสผ่าน")
    st.stop()

# โค้ดเดิมต่อด้านล่าง...
```

---

## 💰 ค่าใช้จ่าย

✅ **ฟรี 100%** สำหรับ:
- Streamlit Cloud (1 app per account, public repo)
- GitHub (public repos ฟรี ไม่จำกัด)
- Groq API (เพื่อนแต่ละคนใช้ key ตัวเอง — ฟรี ~14,400 req/วัน)

---

## ❓ FAQ

### เพื่อนต้องสมัคร Streamlit Cloud ไหม?
**ไม่ต้อง** เพื่อนแค่เปิดลิงก์ในเบราว์เซอร์ก็ใช้ได้เลย

### มีกี่คนใช้พร้อมกันได้?
Streamlit Cloud ฟรีรองรับการใช้งานทั่วไปได้ดี — หลายคนพร้อมกันได้ไม่จำกัด แต่ถ้าใช้หนักมากๆ อาจช้าลง

### ข้อมูลที่กรอกจะถูกเก็บไหม?
**ไม่** API Key และบทความที่กรอก ไม่ได้บันทึกไว้ที่ server ของเรา ส่งไปยัง Groq โดยตรง

### ลิงก์ public ใครก็เข้าได้?
ใช่ ลิงก์เป็นสาธารณะ — แต่เพื่อนต้องมี Groq API Key ของตัวเองถึงจะใช้ได้
ถ้าอยากจำกัด → เพิ่ม password (ดูส่วนปรับแต่งด้านบน)

---

## 📞 ติดต่อ

ถ้าติดปัญหา ติดต่อ: **[ใส่ข้อมูลติดต่อของคุณ]**

---
name: diagram-design
description: สกิลสำหรับ AI Agent ที่ช่วยออกแบบและวาดไดอะแกรมระดับงานบรรณาธิการ (Editorial Diagram) รองรับ 52 รูปแบบ ออกมาเป็นไฟล์ HTML + SVG ในตัวไฟล์เดียว ปรับสีและฟอนต์ให้เข้ากับแบรนด์ได้อัตโนมัติ (เวอร์ชัน Fork แปลไทยโดยทีม BoomBigNose / Kruoop จากต้นทาง cathrynlavery/diagram-design)
---

# Diagram Design (เวอร์ชันภาษาไทย)

สกิลสำหรับ AI Coding Agent ที่ช่วยให้คุณสั่ง AI วาดไดอะแกรมสวยสะอาดตาระดับงานบรรณาธิการ (**Editorial Diagrams**) ออกมาเป็นไฟล์เดียวจบ (`HTML + inline SVG`) โดยไม่ต้องพึ่งแผนภาพ Mermaid แข็ง ๆ หรือเสียเวลาลากกล่องเองใน Figma

> **เครดิตต้นทาง (Upstream Attribution):**
> พัฒนาต้นทางโดย **Cathryn Lavery (LittleMight)** ที่ [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · สัญญาอนุญาต **MIT License**
> เวอร์ชันนี้เป็น **Fork ภาษาไทย** ที่จัดทำคู่มือภาษาไทยและตัวอย่างคำสั่งสำหรับชุมชน **BoomBigNose / Kruoop** ([kruoop.com/skills](https://kruoop.com/skills))

---

## จุดเด่นของสกิลนี้

- **รองรับ 52 รูปแบบไดอะแกรม** — ตั้งแต่ Architecture Diagram, Flowchart, Sequence Diagram, Quadrant (Impact vs Effort), Pyramid, Sankey, Radar Chart ไปจนถึง Roadmap และ Timeline
- **ดีไซน์สะอาดระดับนิตยสาร** — ยึดกริด 4px เส้นบาง 1px ไม่มีเงาเลอะเทอะ ใช้สีเน้น (Accent Color) เฉพาะจุดสำคัญ 1–2 จุดเพื่อดึงสายตาคนอ่าน
- **ดึงโทนสีและฟอนต์จากแบรนด์ของคุณได้ทันที** — แค่บอก URL เว็บไซต์ ระบบจะปรับพาเลตต์สีและฟอนต์ให้ตรงกับแบรนด์ทุกไดอะแกรมที่สร้างต่อจากนั้น
- **วาดใหม่จากไฟล์เดิมได้** — นำเข้าไฟล์จาก **Mermaid, draw.io, Excalidraw และ PlantUML** แล้วให้ AI จัดหน้าใหม่ให้สวยขึ้นได้
- **ส่งออกได้หลายฟอร์แมต** — ได้ไฟล์ `.html` ที่ดับเบิลคลิกเปิดดูได้ทันที และส่งออกเป็น **SVG** หรือ **PNG** ไปแปะสไลด์ บทความ หรือโพสต์โซเชียลได้
- **ฟรี 100% และไม่ต้องใช้ API Key เพิ่ม** — รันร่วมกับ AI Agent ที่คุณใช้อยู่แล้วได้เลย

---

## รองรับ AI Agent ใดบ้าง

ใช้งานได้กับทุกเครื่องมือที่รองรับมาตรฐาน **Agent Skills** ได้แก่:
- **Claude Code** / **Claude Desktop**
- **Cursor**
- **Codex**
- **GitHub Copilot**
- **Gemini CLI**
- **Cline**, **Windsurf**, **Qoder**, **Factory Droid**, **Pi**, **Kiro**, **OpenCode**, **Amp**

---

## วิธีติดตั้ง

### 1. ติดตั้งผ่าน `skills` CLI (ใช้ได้กับหลาย Agent พร้อมกัน)

```bash
npx skills add veh-wh0/diagram-design
```

*(หรือติดตั้งจากคลังต้นทางโดยตรง: `npx skills add cathrynlavery/diagram-design`)*

### 2. ติดตั้งบน Claude Code (ผ่าน Plugin Marketplace)

```text
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

### 3. ติดตั้งบน Codex

```bash
codex plugin marketplace add cathrynlavery/diagram-design
codex plugin add diagram-design@diagram-design
```

### 4. ติดตั้งบน GitHub Copilot

```bash
copilot plugin marketplace add cathrynlavery/diagram-design
copilot plugin install diagram-design@diagram-design
```

### 5. ติดตั้งบน Claude Desktop

หากต้องการอัปโหลดเข้า Claude Desktop (**Customize → Skills → Upload a skill**) ให้สร้างไฟล์ ZIP ขนาดกะทัดรัดก่อนด้วยคำสั่ง:

```bash
python3 scripts/build-claude-skill-zip.py
```

จะได้ไฟล์ `dist/diagram-design-claude-skill.zip` สำหรับอัปโหลดทันที

---

## ตัวอย่างคำสั่งใช้งานภาษาไทย

หลังติดตั้งแล้ว สามารถพิมพ์สั่ง AI เป็นภาษาไทยได้เลย เช่น:

- *"ช่วยวาด Architecture Diagram ของระบบแอปผมหน่อย มี Frontend, Backend, Database และ Redis Cache ขอโทนสะอาด ๆ อ่านง่าย"*
- *"สร้าง Quadrant Chart เปรียบเทียบโปรเจกต์ไตรมาสนี้ แยกแกน Impact กับ Effort ให้หน่อย"*
- *"วาด Sequence Diagram ขั้นตอนการล็อกอินด้วย Bearer Token และ Refresh Token ตอนเจอ 401"*
- *"Onboard diagram-design ให้เข้ากับเว็บ https://yourbrand.com แล้ววาดไดอะแกรมภาพรวมบริการของเรา"*
- *"เอาโค้ด Mermaid นี้ไปวาดใหม่ด้วย diagram-design ให้สวยขึ้นหน่อย"*

AI จะเลือกรูปแบบไดอะแกรมที่เหมาะสม วางแผนโครงสร้าง แล้วสร้างไฟล์ `.html` พร้อม SVG ในตัวให้คุณเปิดดูและนำไปใช้งานต่อได้ทันที

---

## ข้อควรทราบก่อนใช้งาน

- คุณภาพของเลย์เอาต์ขึ้นอยู่กับโมเดล AI ที่ใช้งาน และคำสั่งเดิมอาจจัดวางตำแหน่งต่างกันเล็กน้อยในแต่ละรอบ
- ไฟล์ผลลัพธ์เป็น `HTML + SVG` สำหรับนำไปเผยแพร่ (สไลด์ บทความ โพสต์) ไม่ใช่ไฟล์ข้อความที่แก้โค้ดแล้ว diff ใน Git ง่ายเหมือน Mermaid — หากต้องการแก้สามารถสั่ง AI วาดใหม่หรือแก้ SVG โดยตรงได้
- อ่านรายละเอียดต้นฉบับเต็มได้ที่ [README.md](./README.md) และ [skills/diagram-design/SKILL.md](./skills/diagram-design/SKILL.md)

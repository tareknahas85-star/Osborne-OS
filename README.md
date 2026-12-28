<!-- TANA-LAB-BRAND-V2-START -->
<p align="center">
  <img src="https://raw.githubusercontent.com/tareknahas85-star/tareknahas85-star/main/assets/banners/osborne-os.png" alt="Osborne OS — TaNa Lab" width="100%">
</p>

<p align="center">
  <a href="https://github.com/tareknahas85-star"><img src="https://img.shields.io/badge/TaNa_Lab-Open_Source-0B192C?style=for-the-badge&logo=github&logoColor=00B4D8" alt="TaNa Lab"></a>
  <a href="https://www.youtube.com/playlist?list=PLKVCo2bD6tZ0"><img src="https://img.shields.io/badge/YouTube-Playlist-F15A24?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube Playlist"></a>
  <a href="https://github.com/tareknahas85-star/Osborne-OS/releases/latest"><img src="https://img.shields.io/badge/Download-Latest_Release-00B4D8?style=for-the-badge&logo=github&logoColor=white" alt="Latest Release"></a>
</p>
<!-- TANA-LAB-BRAND-V2-END -->

<div align="center">

# Osborne OS

**كمبيوترك كلو بكرت SD بجيبتك.**

*Your whole computer on an SD card, in your pocket.*

[![License: MIT](https://img.shields.io/badge/license-MIT-D84A32.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/tareknahas85-star/Osborne-OS?color=D84A32)](https://github.com/tareknahas85-star/Osborne-OS/releases/latest)

[بالعربي](#arabic) &nbsp;·&nbsp; [English](#english) &nbsp;·&nbsp; [📘 الدليل التفاعلي · Interactive guide](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v1.0.0/Osborne-OS-Guide.html)

| سطح المكتب والملفات<br>Desktop and files | قائمة التطبيقات<br>App menu |
|:---:|:---:|
| ![Osborne OS: desktop and files](docs/screenshots/desktop.png) | ![Osborne OS: app menu](docs/screenshots/apps.png) |
| **أول تشغيل**<br>**First start** | **مراقب النظام**<br>**System monitor** |
| ![Osborne OS: first start](docs/screenshots/welcome.png) | ![Osborne OS: system monitor](docs/screenshots/monitor.png) |

<sub>لقطات حقيقية من الصورة الجاهزة v2.9.0 وهي شغالة على جهاز وهمي.</sub>

<sub>Real screenshots of the ready-made v2.9.0 image running in a virtual machine.</sub>

</div>

---

## ⚡ التحميل · Download

### 💿 Ready-made image · الصورة الجاهزة (v2.9.0)

The complete system, ready to write to an SD card or USB stick (32 GB or more). The installer runs on Windows.

> ℹ️ **Installer updated (29 Dec 2026):** it now fits the system to the size of the card, so 32 and 64 GB cards can start too. If you downloaded `Install-Osborne.ps1` before that, download it again. Tested on virtual 32, 64 and 128 GB cards, not yet on real small cards.

[⬇️ Install-Osborne.cmd](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v2.9.0-image/Install-Osborne.cmd) &nbsp;·&nbsp; [⬇️ Install-Osborne.ps1](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v2.9.0-image/Install-Osborne.ps1) &nbsp;·&nbsp; [📄 Release page · صفحة الإصدار](https://github.com/tareknahas85-star/Osborne-OS/releases/tag/v2.9.0-image)

1. Download both files into the same folder. The installer downloads the rest (about 3.6 GB).
2. Insert the card, double-click `Install-Osborne.cmd` and accept the administrator prompt.
3. Choose the card, tick the confirmation box and install. ⚠️ **Everything on the card will be erased.**
4. Boot from the card (F12, F9 or Esc, depending on the computer).
5. On first start, choose a password for your encrypted files, then sign in with user `tarek` and password `osborne`. The system makes you choose a new password right away.

<div dir="rtl">

النظام الكامل، جاهز ينكتب على كرت SD أو فلاشة (32 غيغا أو أكتر). برنامج التنصيب بيشتغل على ويندوز.

> ℹ️ **تحديث المثبّت (29 كانون الأول 2026):** صار يظبّط النظام على حجم الكرت، فكروت 32 و64 غيغا صارت تقلّع كمان. إذا نزّلت `Install-Osborne.ps1` قبل هالتاريخ، نزّله من جديد. تجرّب على كروت وهمية 32 و64 و128 غيغا، ولسا ما تجرّب على كروت صغيرة حقيقية.

1. نزّل الملفين اللي فوق بنفس المجلد. برنامج التنصيب بينزّل الباقي لحالو (حوالي 3.6 غيغا).
2. حط الكرت بالقارئ، ودبل كليك على `Install-Osborne.cmd`، ووافق على صلاحيات الأدمن.
3. اختار الكرت، وعلّم صندوق التأكيد، وكمّل. ⚠️ **كل شي على الكرت رح ينمسح.**
4. أقلع من الكرت (F12 أو F9 أو Esc حسب جهازك).
5. بأول تشغيل، اختار كلمة سر لملفاتك المشفّرة، وبعدها ادخل باسم `tarek` وكلمة السر `osborne`. النظام بيخليك تختار كلمة سر جديدة فوراً.

</div>

### 🛠️ Build it yourself · ابنيه بإيدك

| 📘 Guide · الدليل | Setup script · سكربت الإعداد | Autoinstall · التنصيب الآلي | Full guide · الدليل الكامل |
|---|---|---|---|
| [⬇️ Interactive guide · الدليل التفاعلي](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v1.0.0/Osborne-OS-Guide.html) | [⬇️ 02-post-install-setup.sh](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v1.0.0/02-post-install-setup.sh) | [⬇️ autoinstall-user-data.yaml](https://github.com/tareknahas85-star/Osborne-OS/releases/download/v1.0.0/autoinstall-user-data.yaml) | [📄 01-Build-Guide.md](./01-Build-Guide.md) |

📘 **Start here:** the interactive guide is one HTML file that works offline on any device. Download it and open it in any browser.
📘 **ابدأ من هون:** الدليل التفاعلي ملف واحد بيشتغل بلا نت على أي جهاز. نزّلو وافتحو بأي متصفح.

The build files and `SHA256SUMS.txt` are on the [releases page](https://github.com/tareknahas85-star/Osborne-OS/releases/tag/v1.0.0).

ملفات البناء وملف `SHA256SUMS.txt` بـ[صفحة الإصدارات](https://github.com/tareknahas85-star/Osborne-OS/releases/tag/v1.0.0).

---

<a id="arabic"></a>

## 🇸🇾 بالعربي

دليل وسكربتات بتحوّل كرت SD حجمو 128 جيجا لكمبيوتر بتحملو بجيبتك.

هو نظام أوبونتو حقيقي عالكرت، مو نسخة تجريبية مؤقتة. بتحط الكرت بأي كمبيوتر تقريبًا فبيقلع بنظامك أنت، بملفاتك وبرامجك. سطح المكتب خفيف وسريع، وملفاتك محفوظة بقسم مقفول من الكرت ما حدا بيقدر يفتحو بدون كلمة السر.

### الملفات الموجودة هون

- [`01-Build-Guide.md`](./01-Build-Guide.md) هو الدليل الكامل، خطوة خطوة
- [`02-post-install-setup.sh`](./02-post-install-setup.sh) سكربت بتشغّلو بعد التنصيب. بيجهّزلك سطح المكتب والشبكة وباقي الأمور
- [`autoinstall-user-data.yaml`](./autoinstall-user-data.yaml) ملف جاهز بينصّبلك النظام. **جواتو قيم فاضية** (`CHANGE_ME_HASH_NOT_PLAINTEXT` و `CHANGE_ME_TEMPORARY_PASSPHRASE`). حط قيمك الخاصة قبل ما تستخدمو

### شغلات منيح تعرفها

- الكرت مقسوم لـ 4 أقسام، منشان النظام يقلع عالأجهزة القديمة والجديدة سوا
- ملفاتك بقسم مقفول خاص فيها، بعيد عن قسم النظام. وإذا نصّبت النظام من جديد بعدين، ملفاتك بتضل سليمة
- انضافت كم إعدادات منشان الكرت يعيش أطول، لأن كروت SD بتتعب من كتر الكتابة عليها

⚠️ **قبل ما تشغّل هاد عكمبيوتر حقيقي:** جرّبو أول شي عجهاز تجريبي أو قرص فاضي. لأنك إذا اخترت القرص الغلط بالغلط، ممكن تمسح كل شي عليه.

---

<a id="english"></a>

## 🇬🇧 In English

A guide and scripts to turn a 128GB SD card into a computer you carry in your pocket.

It is a real Ubuntu system on the card, not a live or test copy. You put the card in almost any computer and it starts your own system, with your own files and programs. The desktop is light and fast, and your files are kept in a locked part of the card that nobody can open without your password.

### The files here

- [`01-Build-Guide.md`](./01-Build-Guide.md) is the full guide, step by step
- [`02-post-install-setup.sh`](./02-post-install-setup.sh) is a script you run after the install. It sets up the desktop, the network and the rest
- [`autoinstall-user-data.yaml`](./autoinstall-user-data.yaml) is a ready file that installs the system for you. **It has empty values inside** (`CHANGE_ME_HASH_NOT_PLAINTEXT` and `CHANGE_ME_TEMPORARY_PASSPHRASE`). Put your own values before you use it

### Good to know

- The card is cut into 4 parts, so the system starts on old computers and new ones too
- Your files sit in their own locked part, away from the system part. If you install the system again later, your files stay safe
- Some settings are added to make the card live longer, because SD cards get tired from too much writing

⚠️ **Before you run this on a real computer:** try it first on a test machine or an empty disk. If you pick the wrong disk by mistake, you can erase everything on it.

---

## 🎬 الفيديوهات · Videos

🎬 Watch the whole thing on YouTube (made with AI help, Shami voice) · شوف كل شي عاليوتيوب (معمول بمساعدة الذكاء الاصطناعي، وصوت شامي):

- ▶️ [Full walkthrough · الشرح الكامل](https://www.youtube.com/playlist?list=PLKVCo2bD6tZ0)
- 📺 [Step by step · خطوة بخطوة](https://www.youtube.com/playlist?list=PLXL-Sy6MwrZQ)

---

## Contribute · ساهم معنا

Want to help? Read [CONTRIBUTING.md](CONTRIBUTING.md). Issues labelled [`good first issue`](../../labels/good%20first%20issue) are an easy start, and questions or ideas are welcome in [Discussions](../../discussions).

بدك تساعد؟ اقرا [CONTRIBUTING.md](CONTRIBUTING.md). المهام اللي عليها [`good first issue`](../../labels/good%20first%20issue) بداية سهلة، وأي سؤال أو فكرة احكيها بـ [Discussions](../../discussions).

## ليش اسمو Osborne؟ · Why "Osborne"?

> **ليش اسمو Osborne؟** سنة 1981 طلع **Osborne 1**، أول كمبيوتر محمول نجح بالسوق. وزنو كان حوالي 11 كيلو، شاشتو صغيرة 5 إنش، وكانو يحملوه متل الشنطة. بس فكرتو كانت كبيرة: كمبيوترك معك وين ما رحت.
>
> **وشو علاقتنا فيه؟** نفس الحلم، بس صار أخف بكتير. **Osborne OS** هو أوبونتو حقيقي متنصّب عكرت SD حجمو 128 جيجا: بتحطو بأي كمبيوتر تقريباً، بيقلع بنظامك إنت ببرامجك وملفاتك، وملفاتك بقسم مقفول بكلمة سر. يعني كمبيوترك كلو صار وزنو غرامين وبيفوت بجيبتك.

> **Why "Osborne"?** In 1981 the **Osborne 1** became the first portable computer to sell well. It weighed about 11 kg, had a 5-inch screen, and you carried it like a suitcase, but the idea was big: your computer goes wherever you go. **Osborne OS** keeps that idea and makes it fit in your pocket: a real Ubuntu install on a 128GB SD card that boots on almost any PC, with your files in an encrypted part of the card.

## License · الرخصة

MIT © 2026 Tarek Nahas — see [LICENSE](LICENSE).

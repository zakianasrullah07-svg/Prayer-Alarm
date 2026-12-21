# Namaz Timings (Free4Talk App)

Files:
- index.html : page
- style.css  : design
- app.js     : logic + Aladhan API (koi API key nahi chahiye)

## Local chalane ka tareeqa
1. VS Code mein folder kholen (File -> Open Folder).
2. Extension "Live Server" install karein.
3. index.html par right click -> "Open with Live Server".

## Online (link) hosting
Netlify: https://app.netlify.com/drop par poora folder drag and drop karein, link mil jayega.
GitHub Pages: repo banayein, files upload karein, Settings -> Pages -> Deploy from branch (main).

## Free4Talk par submit
Room -> Application -> App Store -> Add New App, wahan apna hosted link dein.

## Settings
- Default country Pakistan, shehr Faisalabad. Country badalne par uska sahi calculation method aur Asr ka tareeqa khud set ho jata hai.
- Dropdown mein shehr na ho to "kisi aur shehr ko search karein" se duniya ka koi bhi shehr dhoond sakte hain (Open-Meteo geocoding, free).
- Shehr, zaban (Urdu/English), alert on/off sab save ho jata hai.

## Awaazen (fixed, koi choice nahi)
- Namaz ke waqt par: sounds/adhan.mp3 (Fajr ke liye alag chahiye to sounds/adhan-fajr.mp3, optional).
- Namaz ke 10 minute baad: sounds/alarm.mp3.
- Dono files sounds/ folder mein rakh den, baaqi sab khud chalta hai. File na ho to bell bajti hai.
- Settings mein sirf Alert on/off aur "Test" buttons hain.
- Browser ki wajah se: page par ek dafa click zaroori hai, aur Free4Talk ka tab khula rehna chahiye.

## Mulk / shehr
- Pakistan, Kashmir (Azad Kashmir aur Srinagar waghera), Falastin (Al-Quds, Gaza, Ramallah, Hebron...) sab se upar hain, phir baaqi mulk.
- Search mein Israel ke label wale nateeje hide hote hain.

## Keep Alarm Active (pop-out window)
- Settings (gear icon) -> "Keep Alarm Active" dabayein, ek chhoti alarm window khulegi.
- Is window ko khula rakhein, aur us mein ek dafa click karein (sound unlock) aur notification "Allow" karein.
- Free4Talk mein Chat/Social par jane par bhi alarm isi window se bajta rahega.
- Pop-up block ho to browser mein is site ke liye pop-ups allow karein.

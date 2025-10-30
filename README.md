# Label Express - לייבל אקספרס

אתר תדמית לעסק ייצור מדבקות

## 📋 אודות הפרויקט

אתר תדמית מקצועי עבור לייבל אקספרס - מפעל לייצור מדבקות.
המטרה העיקרית היא להופיע בגוגל במיקום גבוה, במיוחד בחיפוש לפי שם העסק.

## 📞 פרטי התקשרות

- **טלפון:** 04-6662111
- **נייד:** 054-7878154
- **אימייל:** labelexpress.order@gmail.com

## 🏗️ מבנה האתר

האתר יכלול את הדפים הבאים:

1. **Header** - כותרת עליונה
2. **דף ראשי** - עמוד הבית
3. **מוצרים, שירותים ודוגמאות** - תיק עבודות וקטלוג
4. **טכנולוגיה** - תהליכי הייצור והציוד
5. **לקוחות** - המלצות ולקוחות מרוצים
6. **אודות** - על החברה
7. **סרטונים** - גלריית וידאו
8. **צור קשר** - טופס יצירת קשר ופרטים
9. **Footer** - כותרת תחתונה

## 🛠️ טכנולוגיות

### Frontend
- **Framework:** Next.js (Vercel)
- **Styling:** Tailwind CSS
- **Hosting:** Vercel (frontend)

### Backend
- **Hosting:** Heroku
- **Database:** Supabase (במידת הצורך)

## 🌐 אפשרויות דומיין

- `express-print.ink`
- `express-print.co.il`

## 🎯 מטרות SEO

- אופטימיזציה בסיסית למנועי חיפוש
- דירוג גבוה בגוגל לשם "לייבל אקספרס"
- מטא תגיות בעברית
- תוכן איכותי ורלוונטי
- מהירות טעינה מהירה
- אופטימיזציה למובייל

## 🔍 מתחרים לניתוח

- [slerner.co.il](https://slerner.co.il)
- Tadbik

## 🚀 התחלת עבודה

### דרישות מקדימות

- Node.js (גרסה 18 ומעלה)
- npm או yarn
- Git

### התקנה

```bash
# שכפול הפרויקט
git clone <repository-url>
cd label-express

# התקנת תלויות
npm install

# הרצה בסביבת פיתוח
npm run dev
```

האתר יהיה זמין בכתובת: `http://localhost:3000`

### סקריפטים זמינים

```bash
# הרצת שרת פיתוח
npm run dev

# בנייה לפרודקשן
npm run build

# הרצה בסביבת פרודקשן
npm start

# בדיקת קוד
npm run lint
```

## 📁 מבנה התיקיות

```
label-express/
├── public/          # קבצים סטטיים (תמונות, לוגו)
├── src/
│   ├── app/         # דפי Next.js App Router
│   ├── components/  # קומפוננטות React
│   ├── styles/      # קבצי CSS ו-Tailwind
│   └── utils/       # פונקציות עזר
├── .env.local       # משתני סביבה מקומיים
└── package.json
```

## 🎨 עיצוב ו-UI

- עיצוב מודרני ומינימליסטי
- תמיכה מלאה בעברית (RTL)
- נגישות (WCAG 2.1)
- Responsive Design לכל המכשירים
- צבעים משרדיים ומקצועיים

## 📝 משימות פיתוח

- [ ] הקמת פרויקט Next.js + Tailwind
- [ ] עיצוב Header ו-Footer
- [ ] בניית דף ראשי
- [ ] דף מוצרים ושירותים
- [ ] דף טכנולוגיה
- [ ] דף לקוחות
- [ ] דף אודות
- [ ] גלריית סרטונים
- [ ] טופס צור קשר
- [ ] אינטגרציה עם Supabase (במידת הצורך)
- [ ] אופטימיזציית SEO
- [ ] בדיקות ואבטחה
- [ ] פריסה ל-Vercel/Heroku

## 🔐 משתני סביבה

צור קובץ `.env.local` בשורש הפרויקט:

```env
# Supabase (במידת הצורך)
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Email Service (לטופס יצירת קשר)
EMAIL_SERVICE_API_KEY=your-email-api-key
```

## 📱 יצירת קשר עם המפתח

לשאלות או בעיות, צרו קשר דרך:
- Issues בגיטהאב
- אימייל ישיר

## 📄 רישיון

© 2025 Label Express. All rights reserved.

---

**Built with ❤️ for Label Express**

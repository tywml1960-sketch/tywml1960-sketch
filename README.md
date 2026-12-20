<div align="center">

<img src="logo.jpg" width="120" alt="Momen" />

# مؤمن · Momen

**ببني تطبيقات وأدوات ذكاء اصطناعي بالعربي — بتشتغل فعلًا، مش عروض.**

مبرمج مصري. بشتغل على تطبيقات الذكاء الاصطناعي والأدوات النصية العربية، ومعايا خلفية في المونتاج والمؤثرات البصرية (After Effects).

</div>

---

## عني

ببدأ من المشكلة الحقيقية وبعدين أكتب الكود. أغلب شغلي في حاجتين:

- **أدوات عربية**: النص العربي في البرمجة مكسور افتراضيًا — التشكيل، الهمزات، الأرقام، اللهجات. كل مشروع هنا بيحل جزء من ده، ومكتوب بحيث تقدر تقرا الكود كله وتشغّله عندك في دقيقة.
- **طبقات ذكاء اصطناعي صغيرة وقابلة للفحص**: استرجاع، ترتيب، تقييم، حماية من حقن الأوامر، تقدير تكلفة. مفيش صندوق أسود، وكل مشروع معاه اختبارات بتشتغل.

كل مشروع مكتوب بالعربي في الشرح، وبايثون في الكود، وبيشتغل من غير مفاتيح API مدفوعة إلا لو المشروع محتاج موديل خارجي بطبيعته.

---

## المشاريع

| # | المشروع | إيه اللي بيعمله |
|---|---|---|
| 01 | [arabic-text-normalizer](https://github.com/tywml1960-sketch/01-arabic-text-normalizer) | توحيد النص العربي قبل البحث أو التخزين: تشكيل، همزات، تاء مربوطة، أرقام عربية. بدون أي مكتبة خارجية. |
| 02 | [mini-rag](https://github.com/tywml1960-sketch/02-mini-rag) | استرجاع مستندات محلي بـ TF-IDF مع اسم الملف ورقم السطر لكل مقطع. |
| 03 | [prompt-injection-guard](https://github.com/tywml1960-sketch/03-prompt-injection-guard) | كاشف حقن الأوامر في النصوص الخارجية قبل ما توصل للموديل — عربي وإنجليزي، مع كشف الحروف المخفية. |
| 04 | [llm-eval-kit](https://github.com/tywml1960-sketch/04-llm-eval-kit) | تقييم ردود أي موديل بيتكلم OpenAI-compatible API: حالات، درجات، تقرير JSON، وكود خروج للـ CI. |
| 05 | [token-cost-estimator](https://github.com/tywml1960-sketch/05-token-cost-estimator) | تقدير عدد التوكنز والتكلفة بالدولار لأي برومبت قبل إرساله، بحساب مختلف للعربي. |
| 06 | [dataset-dedup](https://github.com/tywml1960-sketch/06-dataset-dedup) | شيل المكرر والقريب من المكرر من داتاسيت نصي بـ MinHash + LSH، مع تقرير بالمجموعات. |
| 07 | [chat-memory](https://github.com/tywml1960-sketch/07-chat-memory) | ذاكرة محادثة على SQLite: آخر الرسائل + الأقرب لموضوع السؤال، بترتيب زمني. |
| 08 | [arabic-sentiment-lite](https://github.com/tywml1960-sketch/08-arabic-sentiment-lite) | تحليل مشاعر النص العربي المصري بـ Naive Bayes مكتوب من الصفر، مع تحقق متقاطع ٥ طيات. |
| 09 | [tiny-neural-net](https://github.com/tywml1960-sketch/09-tiny-neural-net) | شبكة عصبية ببايثون خالص: forward، backprop باليد، تحقق من التدرجات عدديًا، وتدريب على moons وspiral. |
| 10 | [prompt-library](https://github.com/tywml1960-sketch/10-prompt-library) | مكتبة برومبتات محلية بأسماء ووسوم ومتغيرات، بحث وتصدير Markdown. |
| 11 | [keyboard-layout-fixer](https://github.com/tywml1960-sketch/11-keyboard-layout-fixer) | يصلّح النص اللي اتكتب على لغة الكيبورد الغلط، في الاتجاهين عربي ↔ إنجليزي. |
| 12 | [terminal-snake](https://github.com/tywml1960-sketch/12-terminal-snake) | لعبة الثعبان في الترمنال ببايثون خالص، منطق منفصل عن الشاشة ومتجرّب. |
| 13 | [image-to-ascii](https://github.com/tywml1960-sketch/13-image-to-ascii) | تحويل أي صورة لفن ASCII في الترمنال أو في ملف. |
| 14 | [hijri-date](https://github.com/tywml1960-sketch/14-hijri-date) | تحويل التاريخ الميلادي ↔ الهجري (تقويم حسابي) بأسماء الشهور العربية. |
| 15 | [csv-cleaner](https://github.com/tywml1960-sketch/15-csv-cleaner) | تنظيف CSV: هيدرز، صفوف فاضية ومكررة، أعمدة فاضية، وتقرير بكل تغيير. |
| 16 | [markdown-toc](https://github.com/tywml1960-sketch/16-markdown-toc) | فهرس تلقائي لملفات Markdown، بيعرف العناوين العربية ويتجاهل اللي جوه بلوكات الكود. |
| 17 | [url-shortener](https://github.com/tywml1960-sketch/17-url-shortener) | خدمة اختصار روابط على stdlib + SQLite، بترفض أي سكيم غير http/https. |
| 18 | [password-strength](https://github.com/tywml1960-sketch/18-password-strength) | قوة كلمة السر بالإنتروبي مع خصم الأنماط الشائعة، وتحذيرات عربية. |
| 19 | [text-diff](https://github.com/tywml1960-sketch/19-text-diff) | فرق بين نصين على مستوى الكلمة مش السطر. |
| 20 | [json-to-table](https://github.com/tywml1960-sketch/20-json-to-table) | تحويل JSON لجدول Markdown أو CSV مع تفليح المفاتيح المتداخلة. |
| 21 | [arabic-date-parser](https://github.com/tywml1960-sketch/21-arabic-date-parser) | يفهم «بكرة» و«الأحد الجاي» و«بعد ٥ أيام» ويحوّلها لتاريخ. |
| 22 | [todo-cli](https://github.com/tywml1960-sketch/22-todo-cli) | قائمة مهام في ملف JSON بأولويات. |
| 23 | [log-analyzer](https://github.com/tywml1960-sketch/23-log-analyzer) | تحليل لوج ويب: أكتر المسارات، الأخطاء، والعملاء. |
| 24 | [word-frequency-arabic](https://github.com/tywml1960-sketch/24-word-frequency-arabic) | تكرار الكلمات في النص العربي بعد توحيده، مع bigrams. |
| 25 | [image-resizer](https://github.com/tywml1960-sketch/25-image-resizer) | تصغير دفعة صور بنسبة الأبعاد، بدون تكبير. |
| 26 | [bm25-search](https://github.com/tywml1960-sketch/26-bm25-search) | ترتيب نتائج البحث بخوارزمية BM25. |
| 27 | [ngram-language-model](https://github.com/tywml1960-sketch/27-ngram-language-model) | موديل لغوي حرفي مع perplexity وتوليد نص. |
| 28 | [arabic-spellcheck](https://github.com/tywml1960-sketch/28-arabic-spellcheck) | تصحيح إملائي عربي بأخطاء شائعة ومسافة Damerau-Levenshtein. |
| 29 | [image-knn-classifier](https://github.com/tywml1960-sketch/29-image-knn-classifier) | تصنيف صور بـ k-NN على خصائص لونية، بدون موديل جاهز. |
| 30 | [prompt-regression](https://github.com/tywml1960-sketch/30-prompt-regression) | قارن نسختين من البرومبت واعرف أنهي حالات اتراجعت. |
| 31 | [deepseek-lab](https://github.com/tywml1960-sketch/deepseek-lab) | مساحة تجارب DeepSeek (قيد الإنشاء، v0.2): فحص بيانات، تقييم بوضع محاكاة، وخطة تدريب. |

---

## الأدوات

`Python` · `TypeScript` · `Node.js` · `SQLite` · `Cloudflare Workers` · `Git` · `After Effects`

---

<div align="center">
<sub>كل مشروع في القايمة مفتوح، ليه README بالعربي، واختبارات بتشتغل بأمر واحد.</sub>
</div>
---
name: cockroach-all-niche-reels
description: Cockroach All-Niche Reels — edit short vertical videos in ANY niche/topic (faith, fitness, business, drama, nature/travel, hotel, food, tech/tools, motivation, comedy, education, product/agency, music, family) in the style studied 2026-12-27 from the user's Drive reference set (moh fitness / discipline / moh 5-7 + 1101 nature series): small white text, cumulative list reveal, black payoff card, lyric captions, beat cuts, -14 LUFS, grade chosen per niche. Use when user sends footage of any topic or asks "es trah ki video edit karo". Original footage/script/music only — never reuse reference clips, lyrics or songs.
---

# Cockroach All-Niche Reels

Style recipe measured from 8 reference videos (frames + ffprobe + loudness),
metadata checked on 19 of 23 sent files. Reference = style only, never a remake:
new footage, new words, licensed/original music. Do not copy their text lines,
lyrics, faces or clips into a deliverable.

**2026-12-27 expansion (user order):** ye skill sirf fitness/faith ke liye nahi —
har niche/topic par same style system chalega. Niche sirf 3 cheezein badalta hai:
(1) grade/colour, (2) hook + list ke alfaaz, (3) payoff. Text system, cut pace,
audio aur QC har niche mein same rehte hain.

## Core look (har niche mein same)

- Format: 1080x1920, 30fps, H.264+AAC. Sweet spot 7-15s list reels,
  15-35s tour/story/music. First frame par hi hook text + action, no intro/logo.
- Camera: phone footage, locked-off ya slow push, subject mid-frame,
  text ke liye headroom. Action full dikhao, cut movement par.
- Cut pace: new shot every 1-2.5s. Hard cuts only, no transitions,
  no zooms/speed ramps (tour niches mein slow pan chalega, dekho niche table).
- Audio: -14 LUFS integrated, true peak <= -1 dBTP. Reference ke do clips
  hadd se loud thay (-10.7, -6.1) — copy mat karo. Ek reference (0806) pura
  silent tha: delivery se pehle mean volume lazmi measure karo, silent kabhi ship nahi.
- Music: original/licensed only, beat par cut, last 0.5s fade,
  `loudnorm I=-14:TP=-1:LRA=11`. Voice over music: music -12dB duck.

## Grade per niche (ek choose karo, poori video same)

| Niche | Grade | Notes |
|---|---|---|
| Faith / Fitness / Motivation | Dark moody: `eq=brightness=-0.06:contrast=1.12:saturation=0.72,curves=all='0/0 0.25/0.18 0.75/0.82 1/1',vignette=PI/5` | Crushed blacks, orange/red accents saturated, skin grey na ho |
| Nature / Travel | Bright saturated: `eq=brightness=0.03:contrast=1.05:saturation=1.25` | Greens/blues pop, aksar no text ya sirf hook, drone cuts ~2s |
| Hotel / Restaurant tour | Warm clean: `eq=brightness=0.04:contrast=1.06:saturation=1.12,colorbalance=rs=0.04:bs=-0.04` | Whites safed rahen, interior warm, slow pan/walk-through |
| Food | Warm tasty: `eq=brightness=0.02:contrast=1.1:saturation=1.3` | Steam/close-up hero shot first, haath + plate mid-frame |
| Business / Agency / Product | Clean premium: `eq=brightness=0.02:contrast=1.08:saturation=1.05` | Screen recording + face cam alternate, UI text parhne layak |
| Drama / Story | Soft cinematic: `eq=brightness=-0.03:contrast=1.08:saturation=0.85,vignette=PI/6` | Faces locked, emotion close-up, dialogue captions lazmi |
| Tech / Tools tutorial | Neutral sharp: `eq=contrast=1.05:saturation=1.0` + sharpen | Screen zooms allowed yahan, step numbers text mein |
| Comedy | Bright natural: `eq=brightness=0.04:contrast=1.05:saturation=1.15` | Punchline par freeze/zoom allowed, reaction shot last |
| Education | Clean bright, text-heavy allowed | Board/screen + teacher alternate, key point box payoff |
| Music performance | Practical light as-is (blue/purple stage) | Lyric captions, sirf angle-change cuts |
| Family / Village / Desi life | Warm natural saturated | Golden hour rakho, zyada grade mat karo, asli awaaz + music low |

## Text system (signature, har niche)

Small white bold sans (Montserrat/Inter Bold look), centred, NO background box,
soft shadow only. Ek video mein ek placement, consistent rakho:

1. Top-centre hook: y ≈ 8-14%, ~34-40px at 1080 wide, 2-4 short lines,
   sentence case ya lowercase.
2. Mid-centre statement: y ≈ 30-38%, ~36px, lowercase, 2 lines;
   manifesto version left-of-centre paragraph ~30px, 10-12 lines.
3. Lyric/dialogue captions: italic bold white, y ≈ 60-64%, ~40-44px,
   ek phrase per caption, awaaz ke sath change. Caption + no-caption
   dono exports jab user maange (identical video, sirf text farq).

Urdu/Roman Urdu text: pango-view PNG overlay, never ffmpeg drawtext.
English bhi PNG overlay prefer karo — exact control milta hai.
Safe area: top 12% / bottom 18% platform UI zones; hook 8-14% par hai
to phone par test karke confirm karo.

## Core templates A-E (sab niches par chalte hain)

A. **Cumulative list**: hook poori video screen par; har ~1s ek naya list
   item neeche add ("your faith / your habits / ..."), 8-10 items tak;
   akhir mein payoff word akela white box black bold text + emoji, ~1s hold.
   Har item par naya shot. — Sab se zyada reusable template.
B. **Chain / proof chain**: hook question 2s -> black card "But it does say
   this...." ~1s -> har beat = ek short line + source/proof bracket mein,
   har beat naya shot, 5-6 beats, strongest shot akhir mein.
   Faith mein: scripture quote invent kabhi nahi, verify ya paraphrase.
   Business/tech mein: proof = result/number/screenshot, fake number kabhi nahi.
C. **Three-part build**: teen matching lines teen locations/shots par,
   phir black card, payoff word-by-word centre ("while God / works / on YOU"),
   last word CAPS. Total ~7s. Kisi bhi 3-part message ke liye.
D. **Fixed banner**: ek ALL-CAPS title + ek chhoti lowercase sub-line
   y≈38% par locked, neeche B-roll montage. Mixed/weak footage ke liye best.
E. **Music performance**: 25-35s, 3-4 camera angles, lyric captions
   (placement 3), sirf angle-change par cut (2-3 cuts). Auto-captions
   proofread lazmi — reference mein ghalat words thay.

## Niche templates (hook -> list/beats -> payoff examples)

Har example original hai, copy-paste ke liye nahi — user ke topic par naya likho.

### 1. Business / Agency / Freelancing
- Template A: hook "Clients don't buy skills, they buy" + list: your speed /
  your proof / your reply time / your samples / your price clarity /
  your follow-up -> payoff box "your TRUST".
- Template B: hook "Agency ne reject kyun kiya?" -> black card "Asal wajah ye thi..."
  -> beats: demo tha, working tool nahi / price clear nahi thi / proof nahi tha
  -> payoff: "working cheez dikhao".
- Screen demo rule: pehle result dikhao (result-first), phir steps.
  Fake earning/client claim kabhi nahi; demo data hai to DEMO label lazmi.

### 2. Drama / Story (CEO drama type)
- 15s, faces locked (same character reference har episode), dialogue captions
  placement 3, har line par naya angle/reaction shot.
- Structure: hook line (shock) 0-3s -> tension beats 3-11s -> cliffhanger
  payoff black card ya freeze 11-15s. Description keywords only, no hashtags
  (CEO Drama rule), AI label on jahan platform maange.
- Original script lazmi; kisi show/movie ke scenes/dialogue copy nahi.

### 3. Nature / Travel
- Template D ya no-text: aerial/wide hero first, cuts ~2s, bright saturated
  grade, sirf ek hook line top-centre ya bilkul text nahi (1101 series style).
- Template C: "subah / dopahar / shaam" teen shots ek hi jagah ke -> payoff
  jagah ka naam white box mein.
- Asli nature awaaz (pani/hawa) music ke neeche low rakho, -14 LUFS total.

### 4. Hotel / Restaurant / Shop tour
- Walk-through order: bahar/entrance -> lobby/reception -> rooms/seating ->
  kitchen/special area -> best view last. Har area 2-3s, slow pan.
- Template A variant: hook "Is hotel mein sab kuch hai" + list areas ke naam
  ek ek karke add -> payoff: naam + sheher white box.
- Price/offer likho to sirf verified; phone/WhatsApp sirf user ka apna number.

### 5. Food / Cooking
- Hero close-up first frame (steam/cheese pull/final dish), phir steps
  reverse ya fast-forward: ingredients -> tayyari -> pakna -> plating.
- Template A: hook "Sirf 5 cheezein chahiye" + ingredient list accumulate
  -> payoff dish ka naam. Har item par usi cheez ka shot.
- Recipe quantities sirf user ki di hui; invent mat karo.

### 6. Tech / Tools / Tutorial
- Result-first: pehle final result 2s, phir steps numbered text
  (1. ... 2. ... placement 1), screen recording sharp, zoom sirf
  jahan click hai.
- Template B: hook "Ye tool free hai?" -> black card "Reality check..."
  -> beats: card chahiye ya nahi / limit kya hai / kis ke liye hai
  -> payoff sach wali line. Channel-post wali honesty yahan bhi.
- Kisi aur ka referral/keys screen par kabhi nahi.

### 7. Motivation (general, faith/fitness se alag)
- Template A/C same, grade dark ya warm natural topic ke hisaab se.
- Hook personal rakho ("2 saal pehle main...") sirf user ki asal kahani;
  fake success story/numbers kabhi nahi.

### 8. Comedy / Desi village humour
- Setup shot -> reaction -> punchline freeze/zoom + text payoff white box.
- Template C variant: teen galat koshishein -> black card -> sahi wala
  funny result. Timing: punchline se pehle 0.3s pause.
- Kisi creator ke jokes/scenes copy nahi; original script.

### 9. Education / Study tips
- Template A: hook "Exam se pehle ye 7 cheezein" + list accumulate,
  har item par book/desk/student shot.
- Template B: hook sawal -> black card "Jawab ye hai..." -> beats
  ek ek point + example bracket mein.
- Facts verify karke likho; ghalat maloomat payoff se buri hai.

### 10. Product / Shop selling
- Hero product rotating/close-up first, phir use hota hua, phir
  size/colour options list (Template A), payoff: price + order tareeqa.
- Price sirf user ki confirmed; "limited offer" sirf asal ho to.

### 11. Family / Kids / Village life
- Warm natural grade, asli awaazein, chhota hook ya no text,
  Template D banner ("gaon ki subah") montage ke upar.
- Bachon ki footage sirf user ki apni/family ki; privacy ka khayal.

### 12. Music / Song
- Template E. Caption + no-caption dono exports.
- Lyrics user ke apne/original; kisi singer ke same lyrics copy nahi.
  Auto-captions har line proofread.

## User-provided reference workflow (2026-12-27, user order)

**Har niche ki reel is tareeqay se banegi:** user khud provide karega —
(1) **reference video** (style sample), (2) **clips** (asal footage),
(3) **background music**, (4) **text** (hook/list/captions/payoff ke alfaaz).
Editor ka kaam: reference ki editing style ko user ke clips+music+text par
match karke reel banana. Yehi default intake hai; kuch missing ho to
pehle wohi maango, khud se invent mat karo.

### Intake checklist (kaam shuru karne se pehle)
- Reference video mila? Niche/topic kya hai? Duration target?
- Clips: kitne, kis order mein, koi clip lazmi first/last?
- Music: file mili, kahan se start, beat drop kahan hai?
- Text: exact alfaaz user ke diye hue — spelling/line-break waisi hi rakho,
  sirf ghalti nazar aye to pehle batao, khud badal kar ship mat karo.
- Caption version chahiye, no-caption, ya dono?
- Kuch missing ho (music/text/clip kam) to ek short message mein saaf
  batao kya chahiye; adhoora guess karke final mat banao.

### Reference analysis (pehle dekho, phir edit karo)
Reference ko frame/audio level par study karo, sirf title/thumbnail par nahi:
1. ffprobe: duration, resolution, fps, audio loudness (LUFS + mean volume).
2. Frames start/mid/end + har cut par: shot count, cut pace (seconds/shot),
   camera movement, grade/colour, text placement/size/style, payoff style.
3. Text beats: hook kab ata hai, list/captions kis timing par badalte hain,
   black card/white box hai ya nahi, last frame kaisa hai.
4. Music: tempo/beat, cuts beat par hain ya dialogue par, fade in/out.
5. Ek line mein style summary likho (template A-E mein se konsa, grade konsa,
   text placement konsi) — phir usi ko match karo.
Honest coverage: reference full dekha ya sample, report mein saaf batao.

### Matching rules
- Reference = **style only**: cut pace, text system, grade, beat timing,
  template structure match karo. Reference ke clips, faces, lyrics, quotes,
  jokes, watermark/logo kabhi copy nahi — footage/text/music user ka apna.
- User ka text exact rakho; list items reference ki timing par accumulate
  karo, payoff reference jaisa (white box / black card / freeze) lekin
  alfaaz user ke.
- Music user ki di hui: beat par cuts, -14 LUFS normalize, last 0.5s fade.
  Music copyrighted lage to batao, platform mute/strike risk warn karo.
- Clips kam hon to shot repeat/slow mat karo chup chaap — pehle batao
  kitne aur chahiye, ya duration chhota rakho.
- Niche reference se alag ho (masalan fitness reference, hotel clips):
  style system same, grade niche table se badlo, text user ka.

### Sample-first rule
- Naya reference/niche pehli dafa aye to pehle **~10s sample** bana kar
  user ki pick lo, phir poori reel. Pasand aya style lock kar do —
  agli reels usi locked style mein, dobara sample nahi.
- Sample/final dono WhatsApp par chhoti MP4 attachment, link nahi.

## Edit workflow (har niche)

1. ffprobe inputs (duration/res/fps/audio). Silent/empty audio pehle reject.
2. Niche pehchano -> grade table se grade, template choose karo:
   <8s=C/D, 8-15s=A/B, tour=walk-through, song=E, drama=15s structure.
3. Original hook/list/payoff pehle likho (user ke alfaaz ya approved draft),
   max ~10 list items, har item <= 4 words. Numbers/prices/claims verified.
4. Shots select: har beat ek shot, strongest last, first frame hook + action.
5. Grade lagao; 3 frames check (skin/contrast/whites).
6. Text PNG overlays (pango-view) beats par timed; list items accumulate,
   gayab nahi hote; payoff box/card akhir mein.
7. Music original/licensed, beat cut, fade, loudnorm -14 LUFS.
8. Export 1080x1920 H.264 crf18-20 + AAC 160k faststart.
   WhatsApp ke liye chhoti copy (<15MB) bhi, in-chat attachment bhejo, link nahi.
9. QC gate: ffprobe final, start/mid/end frames LOOK karo, loudness +
   mean volume (silent nahi), har caption spell-check, safe area check.
   Report mein batao kya check hua, phone test owed hai ya nahi.

## Do / Don't

- Do: lowercase honest tone, ek video ek idea, payoff last 1-2s,
  black card emphasis ke liye, caption + no-caption dono jab maanga jaye,
  niche ke hisaab se grade, result-first jahan selling/tutorial hai.
- Don't: big karaoke captions, coloured words, background boxes (payoff
  ke ilawa), transitions, Ken Burns stills, copied lyrics/quotes/clips/jokes,
  silent exports, >-12 LUFS, fake scripture/quotes/numbers/prices/earning claims,
  doosre creator ka naam/logo/watermark/referral.
- Brand: footer sirf user kahe to. Har public tool/video par Cockroach brand
  rule alag se lagu hai.

## Example briefs (alag niches, same system)

- Fitness A, 11s: hook "You started for the mirror, but discipline changed"
  + list your sleep/food/focus/patience/circle/confidence/character
  -> payoff box "your LIFE". Dark grade, top-centre text.
- Hotel A, 14s: hook "Ek hi jagah, sab kuch" + list lobby/rooms/restaurant/
  kitchen/garden/view -> payoff box hotel naam. Warm clean grade.
- Business B, 12s: hook "Client reply kyun nahi karta?" -> black card
  "Wajah ye hai..." -> beats proof nahi/price clear nahi/follow-up nahi
  -> payoff "pehle working cheez dikhao". Clean premium grade.
- Nature D, 15s: banner "PAHARON KI SUBAH" + sub-line "bina filter ke",
  drone/waterfall montage, bright saturated, no list.
- Food A, 10s: hook "Sirf 4 cheezein" + list aata/cheeni/ghee/elaichi
  -> payoff dish naam. Warm tasty grade, hero shot first.

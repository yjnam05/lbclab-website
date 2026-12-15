# Kakao Emoticon Eye-Tracking Data

Data for "Age Differences in Visual Attention to Emoticons During Real-Time Digital Conversation: A Dyadic Eye-Tracking Study" (LBC Lab, Hanyang University).

Sample: 40 native Korean speakers (18 younger adults, 22 older adults) who held scenario-based KakaoTalk conversations in cross-age dyads. Participant IDs are codes; T = younger, F = older. Occupation and open-ended answers were removed to protect participants' privacy.

## Kakao_Message_Processing.xlsx

One row per conversational turn of the partner, as viewed by the participant (2,240 rows). Durations are in milliseconds.

| Variable | Description |
|---|---|
| Participant | Participant ID |
| Age | Age group (20대 = younger, 50대 = older, i.e. 50s and 60s) |
| Situation_Specific | Scenario roles (Korean) |
| Situation | Relational context: 0 = family, 1 = workplace |
| EmoticonUsage | Emo = emoticon-encouraged, NoEmo = emoticon-prohibited |
| Task | Conversation type: 0 = neutral, 1 = emotional |
| Order | Position of the conversation (1-4) |
| Turn | Turn number within the conversation |
| Length | Text length in characters |
| UtterFT, UtterFC, UtterFFD | Text region: fixation time, fixation count, first fixation duration |
| NorUtterFT, NorUtterFC | UtterFT and UtterFC divided by Length |
| EmoFT, EmoFC, EmoAFD, EmoFFD | Emoticon region: fixation time, fixation count, average fixation duration, first fixation duration |
| EmoPupil | Emoticon region: pupil size |
| UttEmoFT | Fixation time on text and emoticon combined |
| UttFTPro, EmoFTPro | Share of UttEmoFT on the text and on the emoticon |

"-" in an emoticon column: no value (e.g., the turn contained no emoticon). EmoFT = 0: an emoticon was present but not fixated.

## Kakao_Offline_Questions.xlsx

One row per questionnaire item and session (3,028 rows).

| Variable | Description |
|---|---|
| Age | Age group (20 = younger, 50 = older) |
| Relationship | 0 = family, 1 = workplace |
| Senario | Role of the participant (Korean) |
| Gender | 남 = male, 여 = female |
| Participant | Participant ID |
| Emoticon | O = emoticon-encouraged, X = emoticon-prohibited |
| Order | Position of the conversation (1-4) |
| Task | 0 = neutral, 1 = emotional |
| QN, Qnumber | Item codes (Q심 = Q7, psychological distance) |
| QuestionContent | Item wording (Korean) |
| Answer | Rating, 7-point scale; psychological distance uses a 10-point scale (higher = more distant) |

Notes: "경험없음" / "경험 없음" = no relevant experience. Three ratings exceed the 7-point range and are kept as recorded (F13 Q2; F15 Q8 and Q9).

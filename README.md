# Line-Huddle

**Meeting recorder and note-taker for manufacturing teams.** It turns shop-floor huddles, shift handovers and production reviews into clear minutes, tracked action items and searchable records.

---

## Why Line-Huddle

Manufacturing teams hold many short meetings: start-of-shift huddles, shift handovers, daily production reviews, quality and rejection reviews, maintenance stand-ups and customer or supplier calls. Decisions get made in these meetings, but they are rarely written down well:

- Notes depend on who was holding the pen, and are often missing.
- Action items ("check spindle on VMC-3", "hold lot 2417 for inspection") are lost by the next shift.
- Problems that keep coming back are hard to spot because past discussions can't be searched.
- General meeting tools don't know the words of the plant floor (OEE, cycle time, rejection, rework, breakdown, changeover, part numbers, machine IDs).

Line-Huddle records the meeting, writes it up in the language of manufacturing, and makes sure every action has an owner and a due date.

## Who it is for

- **Production supervisors and shift leads** running daily huddles and handovers
- **Plant and operations managers** reviewing production, OEE and losses
- **Quality engineers** running rejection and customer-complaint reviews
- **Maintenance teams** tracking breakdowns and preventive maintenance follow-ups
- **Any company** with a plant floor. It is built first for Sinnova and designed to work for other manufacturers too.

## Core features

### 1. Record
- One-tap recording on a phone, tablet or laptop, including on the plant floor
- Works in noisy places (noise reduction, close-mic mode)
- Records offline and uploads when the connection returns
- Can also join online meetings (Teams, Google Meet, Zoom) or take an uploaded audio file

### 2. Transcribe
- Speech-to-text that labels who said what
- Multiple languages, including mixed-language speech (for example Hindi + English, Thai + English)
- A custom plant vocabulary: machine names, part numbers, customer names, product codes and internal shorthand

### 3. Summarise, manufacturing-aware
Every meeting produces structured minutes, not a generic summary:
- **Key decisions**
- **Action items**: owner, due date, machine or line, priority
- **Issues raised**: breakdowns, quality problems, material shortages, safety observations
- **Numbers mentioned**: output vs. target, OEE, rejection counts, downtime minutes
- **Open questions / carried over**

There are templates for each meeting type: *Shift Huddle, Shift Handover, Daily Production Review, Quality / Rejection Review, Maintenance Review, Safety Talk, Customer Call*.

### 4. Track actions
- Action items carry over automatically to the next huddle until they are closed
- Owners get reminders (email or chat)
- Optional sync to task tools (e.g. Todoist, Linear, Coda, Notion)

### 5. Search and spot trends
- Search across all past meetings: *"What did we decide about the coolant issue on Line 2?"*
- Ask questions in plain language over the meeting history
- Spots problems that keep coming back (*"VMC-3 spindle noise mentioned in 6 huddles this month"*)

### 6. Share
- Minutes ready to send right after the meeting (email, WhatsApp, Teams, PDF)
- Short summaries for managers who weren't there

## Typical flow

```
Start recording ──▶ Transcribe ──▶ Pick meeting template ──▶ Structured minutes
                                                                 │
                     ┌───────────────────────────────────────────┤
                     ▼                    ▼                      ▼
              Action tracker      Searchable archive      Share / export
```

## Privacy and trust

- Everyone in the meeting is told it is being recorded (visible indicator, consent prompt)
- Each company's data is kept separate from every other company's
- Settings for how long audio is kept (e.g. delete audio after transcription, keep text)
- Role-based access: who can see which line's, department's or plant's meetings
- Option to run on the company's own servers for sensitive plants

## MVP scope (v0.1)

1. Record or upload audio (web + mobile-friendly)
2. Transcription with speaker labels
3. Minutes from three templates: Shift Huddle, Production Review, Quality Review
4. Action item list carried over between meetings
5. Share minutes by email / PDF
6. Basic search over past meetings

## Later

- Live joining of Teams / Meet / Zoom calls
- Linking to production data (OEE, rejections, downtime) so meeting numbers can be checked against actuals
- Trend and repeat-problem dashboard
- Integrations with task tools and ERP/MES
- Multi-plant, multi-company admin

## Status

Early planning. This repository will hold the Line-Huddle application.

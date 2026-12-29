# Listener-Clock Floor Control for Classroom Tables Serving Pupils with Hearing Loss

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Collaborative Learning](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=collaborative-learning)

---

### Why We Invented This Technology
WHO's widely cited estimate is about 34 million children with disabling hearing loss. Those in group lessons must follow several classmates speaking in turn or at once, and missing that talk costs them vocabulary, learning and friendships year after year. The best current answer is a multi-talker classroom microphone such as Phonak Roger, but one retailer lists a single student pass-around mic at $1,100 and a consumer cost guide links Roger's high prices to its proprietary technology. Clip-on mics at about $200-$400 usually serve only one wearer, and free phone captions lag and struggle with overlapping voices. The problem therefore stays open for families and schools without funding, although some US pupils get equipment free through special education law. An open alternative would matter most in low-income schools, where many children have no hearing aid at all.

### The Innovation
## Abstract

A low-cost table hub gives each child in a group a wired boom microphone and plays overlapping classmates to a pupil with hearing loss one at a time. Queued playback of colliding speech is already known. The new element is governance: the pupil's unheard backlog, measured in seconds, controls the whole table's conversational floor. A lamp stays amber until the pupil has caught up, then opens a short, rationed reply window for them. Seat lights follow the pupil's playback clock, so each speaker sees when they are actually being heard. Estimated parts cost is $78. The hub needs no internet, speech recognition or stored recordings.

## Background & Prior Work

The incumbents are proprietary classroom remote microphones, such as Phonak's Roger family (recalled), which select or mix talkers. Phone captioning is cheaper but demands fluent reading. [US20080095338A1](https://patents.google.com/patent/US20080095338) queues and accelerates overlapping messages. [US 9,313,335](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9313335) delays concurrent conference speech. [US 10,284,971](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10284971) mixes personal microphones around a table. None, in the excerpts reviewed, makes listener lag govern a shared room's floor.

**Expected margin:** at least five times cheaper than the incumbent, while also delivering overlapped turns separately.

**Basis:** the incumbent costs $500–$1,500 per device (problem statement). This design costs $78 in parts plus $20 assembly, or $98 (estimate). $500/$98 = 5.1 and $1,500/$98 = 15.3.

## Competitive Landscape & Strategic Edge

Hearing-technology suppliers compete on beamforming, wireless range and receiver integration. Conferencing vendors compete on separation and transcription. Both treat overlap as a signal problem at the listener's end. Their shared blind spot is that a pupil who hears a delayed turn perfectly may still lose the chance to answer, because classmates have moved on. Parliamentary procedure handles this with quorums, speakers' lists and reserved replies. This design turns those rules into a measurable control loop. Its strategic edge is wired simplicity: one sampling clock, no pairing, no radio licence, no cloud account, and parts a school technician can replace.

## Core Concept

**Hardware.** One hub serves five seats: one listener and four peers. Every child wears an identical electret boom microphone about 4 cm from the mouth, on a 1 m shielded cable. Two four-channel audio converters (ES7210 class) share one clock and feed an ESP32-S3 microcontroller with 8 MB PSRAM, sampling at 16 kHz and 16 bits. Output goes to closed headphones or a hearing-aid telecoil neckloop. The loop uses 20 turns of 0.2 mm copper wire at 13 cm radius, a 10 Ω series resistor and about 30 mA RMS. Five light segments on the hub face the seats, a centre lamp faces everyone, and the listener has "Again" and "Skip to live" buttons.

**Step 1: Roll call.** Each child speaks their name for three seconds. The hub records noise power N and a leakage matrix A, where A(i,j) is microphone i's power relative to microphone j's while child j speaks. Every 10 ms it takes band power P (300–4,000 Hz) and calculates S = max[0, A⁻¹(P − N)]. Child i is declared talking when, for 50 ms:

- S(i) exceeds four times N(i), and
- S(i) supplies at least half of P(i).

A 300 ms hangover bridges small gaps. The roll call therefore registers who sits where, using no voice identification or stored voiceprint.

**Step 2: Live path and docket.** With no backlog, a single talker passes straight through in under 20 ms (design target). Idle microphones sit at −12 dB so that word onsets survive, dropping to −20 dB once someone holds the channel. If a second child starts, the first stays live. The second child's clean channel is stored from 150 ms before detected onset. When the first turn ends, stored turns play in onset order, and any new speech joins the queue. Playback uses waveform-similarity overlap-add (20 ms windows, 50% overlap, ±5 ms search) at a listener-set rate r of 1.00–1.25, default 1.15. Pauses are trimmed to 150 ms. Overlapped bursts shorter than 0.6 s flash the seat light and remain available through "Again", because a short "no" can matter. The hub returns to live at the first 200 ms gap after the queue empties.

**Step 3: Backlog-governed floor (the central mechanism).** Define B as stored speech duration divided by r, which is the seconds the listener still needs. B drives the centre lamp:

| State | Condition | Meaning to the table |
|---|---|---|
| Off | B ≤ 1.5 s | Talk normally |
| Amber | B > 1.5 s, latched until B = 0 | Finish your sentence, then wait |
| Teal, 2 s | B reaches 0 after amber | Listener may reply first |
| Pulsing amber | B > 8 s | Everyone pause |

The teal privilege is limited to once every 20 seconds, so it cannot freeze discussion. If the listener starts talking during playback, the queue pauses and resumes 0.5 s after they finish. The lamp only advises; it never mutes anyone. Up to 120 s of speech is held (3.84 MB), and only the listener can skip it. Beyond 120 s, the oldest audio is overwritten and a light warns the listener.

**Step 4: Lights on the listener's clock.** A seat light marks whose voice the listener is hearing *now*, not who is talking in the room. During live speech these coincide. During catch-up, the light identifies the delayed voice for the listener. For the child who spoke, seeing their light after they finish is a delivery receipt.

**Step 5: Audibility admission test.** Delayed playback competes with live room sound. While the listener is silent, their own boom microphone, near their ears, estimates that competing level. A queued turn starts only if playback can exceed the level by 10 dB without passing an 80 dBA headphone ceiling. Otherwise it waits up to 2 s with the lamp amber, then plays at the ceiling. Neckloop users set their hearing aid to telecoil-only or a reduced-microphone programme, as fitted by their audiologist.

**Why the loop is needed.** Let s be the fraction of time with one talker and o the fraction with two. Backlog drains without help only if (s + 2o)/r < 1. Two illustrative cases, using assumed rather than measured fractions:

- **Ordinary discussion** (s = 0.60, o = 0.12, r = 1.15): the load is 0.73. A 3 s stored turn needs 2.6 s of playback, but catching up while others keep talking takes 2.6/(1 − 0.73) ≈ 10 s. If peers respect the lamp, it takes 2.6 s.
- **Heated discussion** (s = 0.55, o = 0.30): the load is 1.00. The backlog never drains by signal processing alone.

Faster playback cannot fix the second case comfortably. A visible, bounded social rule can, and it activates only when the arithmetic requires it.

## Physics & Logical Feasibility

Assume speech at 60 dBA at 1 m and noise at 65 dBA. At 4 cm, spherical spreading adds 28 dB, giving 88 dBA and about +23 dB signal-to-noise, versus −5 dB at 1 m. In a 180 m³ room with 0.6 s reverberation, a neighbour 0.8 m away reaches the same microphone at about 64 dBA including reverberation. Talkers are therefore separated by roughly 24 dB, enough for stored channels to be usable without machine-learning separation.

The neckloop estimate gives approximately 0.8 A/m RMS on-axis at 13 cm. That leaves margin for off-axis losses against the 0.4 A/m level recalled from IEC 60118-4. Processing is light, at about 5 million multiply-accumulates per second for time-scaling. All figures are calculated estimates that need bench verification. The key assumption is that boom microphones stay in position.

## Implementation Readiness & Key Constraints

All components are commercially available. A 12-month plan is estimated at $43,000:

- Firmware and circuit board: $22,000
- Twenty prototypes and spares: $3,000
- Acoustic, telecoil and electrical safety tests: $5,000
- Ethics approval and classroom pilot: $10,000
- Open documentation: $3,000

Months 1–4 build and bench-test the hub using recorded overlapping speech. Months 5–7 tune thresholds with adults and audiologists. Months 8–12 run supervised classroom trials against pupils' existing equipment.

The main constraints are cable snagging, microphone hygiene, turn detection for quiet children, and neckloop variation between hearing aids. Breakaway connectors, washable foam covers and per-seat gain set at roll call address the first three. The pilot should measure turns correctly repeated, reply attempts, lamp compliance and listening effort, with success criteria fixed beforehand.

## Utility & Purpose

The hub addresses three failures in group work: not hearing a classmate, not knowing who spoke, and hearing too late to respond. Immediate users are pupils with hearing aids, unaided mild or moderate loss, or no funded remote microphone. Pupils with auditory processing difficulties or those learning in a second language may also benefit, although this needs testing. Teachers gain a visible cue that manages overlap without singling out the pupil verbally. All seats use the same microphones, and the lamp says "the table is catching up", not "this child is behind". Playback is audio, so pre-readers can use it.

## Potential Applications & Impact

The first application is a classroom table of four to six pupils. The same controller suits speech-therapy groups, community meetings, workplace training and family meals. Researchers could use its timing counters, with audio disabled, to study how conversational lag affects participation. That variable is rarely visible in ordinary discussion.

As an enabling technology, listener-clock floor control could be added to captioning, sign-language interpreting or live translation. Each creates a similar lag between speaking and understanding, so B would become caption or interpretation delay. The wider shift is from treating accessibility as one person's receiver problem to treating completed delivery as a condition of fair group discussion. An open specification would let local workshops build compatible hubs and adapt the rules to their culture and language.

## Market/Adoption Feasibility (If Applicable)

Estimated small-batch parts are: controller $9, converters $10, five booms $20, output amplifier $4, headphones $8, neckloop $3, lights $3, board, jacks and buttons $8, enclosure $5, and power bank $8. The total is $78. At roughly 1.5 W, a 5,000 mAh bank should last about 10 hours, covering a school day without mains power. Certification, distribution and support would raise the delivered price, so programmes should not budget on parts alone. Local assembly and ordinary connectors support repair. The largest barriers are school procurement, audiologist confidence and the habit of actually respecting the lamp.

## Risk & Counterarguments

Peers may ignore the lamp, in which case the design reverts to delayed listening. Delay also breaks lip synchrony, so some pupils may prefer "Skip to live" or to have queuing switched off. Accelerated speech can reduce understanding, and r = 1.00 must remain available. A visible lamp could cause stigma despite symmetric seating. Audio should exist only in volatile memory and be erased at power-off, with consent explained to families. Headphone output must be hardware-limited, and the hub does not replace fitted hearing aids. Patents on the queuing layer may still be in force. Publication here does not grant freedom to operate, so builders need a legal check.

## Open Questions & Future Research Directions

How much overlap occurs in real classrooms by age, task and language? What backlog can children tolerate before losing the thread, and is 1.5 s the right amber threshold? Does the teal window increase replies, or does it feel like pressure? Trials should compare live-only, queue-only and full listener-clock modes to isolate the governance effect. Two listeners at one table require separate queues, with the larger B driving the lamp; whether that slows groups excessively is unknown. Later versions could replace wired booms with open wireless audio, provided clock drift and pairing remain manageable. A tactile cue could serve pupils with low vision.

## Novelty Threshold Justification

**Medium Novelty.** Search showed that serial, accelerated playback of overlapping speech is published ([US20080095338A1](https://patents.google.com/patent/US20080095338), [US20150147990A1](https://patents.google.com/patent/US20150147990)), so it is not claimed. [US6959075B2](https://patents.google.com/patent/US6959075B2/en) displays stored-audio progress, but the excerpt does not show it governing other talkers. The new combination, in a room where talkers hear each other without delay, is:

- listener backlog latching a shared floor cue
- a rationed reply window triggered by backlog clearance
- seat lights following the playback clock
- an at-listener audibility test gating playback

The non-obvious step is regulating the talkers' floor from the listener's clock. Only search excerpts were reviewed, not full claims.

## References & Prior Art Checks

- [US20080095338A1](https://patents.google.com/patent/US20080095338): regulating overlapping messages
- [US 9,313,335](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9313335): handling concurrent speech
- [US20150147990A1](https://patents.google.com/patent/US20150147990): intelligibility of overlapping audio
- [US 10,284,971](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10284971): hearing assistance method
- [US6959075B2](https://patents.google.com/patent/US6959075B2/en): replay of conference audio
- Recalled, not searched: IEC 60118-4 (induction loops); RFC 4582 (Binary Floor Control Protocol); Phonak Roger products

**Prior art searched:**

1. "patent simultaneous talkers conference buffer overlapping speech delay second speaker playback sequentially time-compressed catch up real time". Used: US20080095338A1, US 9,313,335.
2. "hearing aid assistive listening group conversation overlapping talkers queued delayed playback one at a time per-speaker microphones indicator light listener still catching up patent". Used: US20150147990A1, US 10,284,971.
3. "patent indicate to talkers that listener's delayed audio playback has not finished, playback backlog lag indicator, turn-taking floor control, buffered speech conversation, reserve listener's turn to reply". Used: US6959075B2.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/listener-clock-floor-control-for-classroom-tables-serving-pupils-with-hearing-loss)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-listener-clock-floor-control-for-classroom-tables-serving-pupils-with-hearing-loss)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-listener-clock-floor-control-for-classroom-tables-serving-pupils-with-hearing-loss)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Listener-Clock-Floor-Control-for-Classroom-Tables-Serving-Pupils-with-Hearing-Loss.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Listener-Clock-Floor-Control-for-Classroom-Tables-Serving-Pupils-with-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Listener-Clock-Floor-Control-for-Classroom-Tables-Serving-Pupils-wit.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/gKLcB5THa0dmXIMCogZ5WAuH2lh3d7vlge8DAHV1rwg)
- [View Implementation Guide on Arweave](https://arweave.net/OioQoVsxivmxRxtUxa23h3nnPDTGJJAp7jtch6Yf_S0)

**Suggested Citation:**
> Unpatentable.org (2026). *Listener-Clock Floor Control for Classroom Tables Serving Pupils with Hearing Loss.* Defensive Publication Series.
> https://unpatentable.org/innovation/listener-clock-floor-control-for-classroom-tables-serving-pupils-with-hearing-loss

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Collaborative Learning",
  "published": "2026-12-29",
  "arweave_main_tx": "gKLcB5THa0dmXIMCogZ5WAuH2lh3d7vlge8DAHV1rwg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "OioQoVsxivmxRxtUxa23h3nnPDTGJJAp7jtch6Yf_S0",
  "value_unlocked": "$3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

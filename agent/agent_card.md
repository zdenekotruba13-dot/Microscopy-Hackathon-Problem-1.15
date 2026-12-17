# Agent card: AI contact-point annotator for AFM force curves

**What it is.** An LLM agent (Anthropic Claude) set up as an AFM data-analysis expert. A system prompt defines the role and rules (see `system_prompt.txt`). The agent has a sandboxed Python/shell environment and web search. It inspects the data, then designs and validates a method with the user. The final method is deterministic and runs at scale.

**Task.** Mark the contact point on Nanosurf WaveMode NMA force curves from PS-LDPE samples in air. The approach contact point is the snap-in. The retract contact point is the pull-off, defined as the force minimum. Each curve is labelled per point as 0, 1 or 2, with flags and a confidence score.

**How it works (retract, the benchmarked task).** Light Savitzky-Golay smoothing (7 points, 2nd order) is used only to *locate* the minimum. The pick is then refined on the raw data within ±3 points. Several quantities are recorded but do not change the pick:
- adhesion, measured against the free-cantilever level
- well-bottom width, which measures how ambiguous the point is
- double-well detection
- ringing, and a confidence score

**Results on 1,400 curves labelled by two trained users (about 2 h of work):**
| | AI–CM | AI–ZO | CM–ZO (human–human) |
|---|---|---|---|
| Mean abs. error (nm) | 14.2 | 13.3 | 13.9 |
| Median abs. error (nm) | 4.1 | 8.0 | 8.1 |
| Agreement score (ICC) | 0.76 | 0.80 | 0.82 |

- The AI agrees with each human about as well as the humans agree with each other.
- On single, sharp wells the AI does better (6–7 nm vs 9.6 nm between humans).
- Its weak spot is double wells (about 23 nm). There the humans pick the first dip and the AI picks the deeper one.
- Over the session, each human drifted away from the AI's picks: CM from 10 to 19 nm, ZO from 9 to 20 nm, after controlling for file. The AI has no fatigue or drift.

**Scale.** All 1,835,008 forward-scan retract curves (7 maps × 512 × 512) were annotated in about 40 s. Every curve has flags and a confidence score: 24 % high, 62 % medium, 14 % low confidence. Low confidence comes almost entirely from double wells and very flat adhesion wells.

**Limits.**
- The approach contact point is not benchmarked against humans.
- The "first dip" alternative convention was tuned on the benchmark.
- The labels follow one convention (deepest minimum). Flat and double wells are inherently ambiguous for everyone.

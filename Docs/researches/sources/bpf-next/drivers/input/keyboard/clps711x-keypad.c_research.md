# Research: sources/bpf-next/drivers/input/keyboard/clps711x-keypad.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/clps711x-keypad.c`
- Purpose: polled keypad driver for CLPS711X using a syscon register to drive columns and GPIO rows for sensing.
- Important symbols/config: `struct clps711x_keypad_data`, per-row `last_state` bitmaps, fixed `CLPS711X_KEYPAD_COL_COUNT == 8`, `poll-interval` property, and `SYSCON1_KBDSCAN` programming.
- Dependencies/integration: depends on syscon/regmap, GPIO descriptors, matrix-keypad helpers, and the input polling API.
- Risks: row input reads are retried until two consecutive samples match, which helps noise but can increase latency; only 8 columns are supported by design; scan/reset logic assumes exclusive ownership of the KBDSCAN syscon bits.
- Study notes: the driver emits `MSC_SCAN` on press transitions; columns are explicitly driven low after each scan step and before polling starts.

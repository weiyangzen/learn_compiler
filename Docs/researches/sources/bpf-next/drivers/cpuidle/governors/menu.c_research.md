# Research: sources/bpf-next/drivers/cpuidle/governors/menu.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/menu.c`
- Purpose: Timer-oriented governor that predicts idle duration using the nearest timer plus a bucketed correction factor and a repeating-interval detector.
- Important symbols/config: `struct menu_device` stores correction factors, interval history, and last timer bucket; `which_bucket()`, `get_typical_interval()`, `menu_select()`, and `menu_update()` are the core heuristics.
- Dependencies: tick/nohz APIs, `gov.h` thresholds, per-CPU governor storage, cpuidle stats such as `last_residency_ns` and polling timeout info.
- Integration role: default high-rating generic governor for many systems; it can decide both state index and whether to stop the scheduler tick.
- Risks/study notes: a lot of behavior depends on the quality of measured vs predicted idle durations and on treating early interrupts as corrections to timer optimism; `needs_update` means reflect/update are split across idle-loop iterations for low exit overhead.

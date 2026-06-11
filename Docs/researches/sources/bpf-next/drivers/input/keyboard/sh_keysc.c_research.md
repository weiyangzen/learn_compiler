# Research: sources/bpf-next/drivers/input/keyboard/sh_keysc.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/sh_keysc.c`
SuperH KEYSC keypad driver built around a threaded ISR that repeatedly drives KEYOUT lines, reads KEYIN lines, and merges samples with bitmap logic (`keys0`/`keys1`) before reporting changes. Hardware mode is selected from `sh_keysc_mode[]`, while platform data (`sh_keysc_info`) supplies keycodes, timing, and mode. Integration is legacy platform-data only with manual resource management, pm_runtime, and wake support; study notes are that the ISR is dense and heavily bit-oriented, so mode/keyout/keyin mismatches would be hard to diagnose.

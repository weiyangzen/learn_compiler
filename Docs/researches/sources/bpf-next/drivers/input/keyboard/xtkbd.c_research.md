# Research: sources/bpf-next/drivers/input/keyboard/xtkbd.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/xtkbd.c`
Minimal XT keyboard serio driver with a fixed 256-entry scancode table. It ignores `0xe0`/`0xe1` prefix bytes rather than building multi-byte state, and otherwise reports EV_KEY/EV_REP transitions directly from the table. Integration is through `SERIO_XT`; the obvious limitation is partial handling of extended XT sequences.

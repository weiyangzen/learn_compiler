# Research: sources/bpf-next/include/linux/kbd_diacr.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kbd_diacr.h`
- Purpose: exports the keyboard accent/diacritic translation table.
- Important symbols: `accent_table[]`, `accent_table_size`.
- Dependencies: `<linux/kd.h>` for `struct kbdiacruc`.
- Integration role: used by keyboard/VT code implementing dead-key and accent composition behavior.
- Risks: global mutable table means callers are likely operating on shared console-wide state, not per-device state.
- Study notes: this is just declaration plumbing; transformation logic is elsewhere.

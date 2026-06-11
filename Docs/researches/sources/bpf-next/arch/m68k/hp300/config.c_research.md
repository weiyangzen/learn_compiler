# Research: sources/bpf-next/arch/m68k/hp300/config.c

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/hp300/config.c`
HP300 platform setup code: parses bootinfo records (`hp300_parse_bootinfo`), exposes `hp300_ledstate`, provides RTC access helpers, binds machine callbacks in `config_hp300`, and identifies the model string from `hp300_models`. Dependencies include machine globals in `machdep`, HP300 boot tags, low-level I/O macros, and `hp300_sched_init`; main risks are the busy-wait RTC protocol and the hard `panic("Unknown HP9000 Model")`, while study should focus on how bootinfo tags and machine callback registration compose the board bring-up path.

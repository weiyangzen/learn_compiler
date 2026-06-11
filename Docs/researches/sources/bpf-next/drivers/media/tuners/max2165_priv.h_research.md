# Research: sources/bpf-next/drivers/media/tuners/max2165_priv.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/max2165_priv.h`
- Purpose: private MAX2165 register map and per-device cached state.
- Important symbols: register address macros, `struct max2165_priv`, and ROM-derived filter/notch configuration fields.
- Dependencies: public `max2165_config`.
- Integration role: state and constants consumed by `max2165.c`.
- Risks: driver correctness depends on these register constants matching hardware docs; there is no stronger abstraction.
- Study notes: useful quick reference when following the register programming sequence.

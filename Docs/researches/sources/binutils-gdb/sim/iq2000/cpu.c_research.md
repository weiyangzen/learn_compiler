# Research: sources/binutils-gdb/sim/iq2000/cpu.c

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/cpu.c`
- Purpose: generated register accessor wrappers for the `iq2000bf` CPU family.
- Key symbols: `iq2000bf_h_pc_get/set` and `iq2000bf_h_gr_get/set` delegate to macros from `cpu.h`.
- Dependencies/integration: includes `sim-main.h` and `cgen-ops.h`; these wrappers are installed into simulator hooks in `iq2000.c`/`model.c`.
- Risks/study notes: behavior is defined mostly by `cpu.h` macros, especially register zero semantics and PC masking.

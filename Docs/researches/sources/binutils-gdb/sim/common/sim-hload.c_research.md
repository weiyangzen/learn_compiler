# Research: sources/binutils-gdb/sim/common/sim-hload.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-hload.c`
- Purpose: generic `sim_load` implementation for hardware-style simulators.
- Important symbols: `sim_load`, `sim_analyze_program`, `sim_load_file`, `STATE_PROG_BFD`, `STATE_LOAD_AT_LMA_P`, `sim_write`.
- Dependencies: BFD for object loading; simulator state macros from `sim-main.h`; memory writer supplied by `sim-hrw.c`.
- Integration role: bridges program analysis/opened BFD state to the lower-level file loader, preserving historical LMA/VMA quirks.
- Risks: backward-compatibility comment documents intentionally odd load behavior; on failure it closes `STATE_PROG_BFD` only in the NULL-result path.
- Study notes: pair with `sim-load.c` to see section iteration and actual memory transfer.

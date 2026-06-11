# Research: sources/binutils-gdb/sim/ppc/gen-itable.h

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/gen-itable.h`
- Purpose/integration: declaration-only header for the instruction table generator.
- Important symbols/risks/study notes: exports `gen_itable_h` and `gen_itable_c`; no policy lives here, but downstream code assumes generated `itable.h`/`itable.c` exist and stay synchronized.

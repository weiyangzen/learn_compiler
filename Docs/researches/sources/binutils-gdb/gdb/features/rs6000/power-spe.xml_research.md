# Research: sources/binutils-gdb/gdb/features/rs6000/power-spe.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-spe.xml`
POWER SPE extension feature: high halves `ev0h`-`ev31h`, 64-bit accumulator `acc`, and `spefscr`. It models the SPE overlay on top of GPR state for e500-style processors. Study note: fixed numbering starts at `32`, overlapping the space where FPRs live in non-SPE models, so description selection is critical.

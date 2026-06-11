# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags_2.S

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags_2.S`
Purpose: second flag-focused immediate-add regression, but varying addends across registers (`±2`, `±3`, etc.) instead of mostly `±1`. Symbols/config: same `test.h` flag masks, same seed classes, but broader imm7 magnitudes. Dependencies/integration: complements `c_compi2opd_flags.S` by proving flags are correct beyond the smallest increments. Risks/study notes: this is especially useful for carry/overflow bugs that only appear with larger low-half transitions.

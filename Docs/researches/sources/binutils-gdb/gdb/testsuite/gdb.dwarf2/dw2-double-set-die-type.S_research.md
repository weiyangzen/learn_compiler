# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-double-set-die-type.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-double-set-die-type.S`
This large hand-written DWARF graph reproduces a simplified C++ template/inheritance case that previously caused GDB to assign a DIE type twice. Important symbols are the dense labeled DIE offsets (`.Ldie_*`), typedef/base/pointer/reference/class/specification relationships, and the `OFFSET` macro that preserves relative references. It integrates as a structural graph regression, not an execution test. Main risks are the intentionally complicated web of forward/specification references and partial type forms; studying it means tracking how the same logical type is reachable through multiple DIE paths.

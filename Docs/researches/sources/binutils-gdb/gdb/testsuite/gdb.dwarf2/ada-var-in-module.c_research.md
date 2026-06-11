# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-var-in-module.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-var-in-module.c`
Purpose: global-data carrier for Ada module-variable lookup tests. It defines two scalar “length” globals and a 9-element array.
Important symbols/configuration: `the_length`, `wrong_length`, `global_array`. Dependencies/integration: companion DWARF likely places these inside an Ada module namespace and checks correct symbol selection. Risks/study notes: contrasting `the_length` vs `wrong_length` suggests negative-match scenarios.

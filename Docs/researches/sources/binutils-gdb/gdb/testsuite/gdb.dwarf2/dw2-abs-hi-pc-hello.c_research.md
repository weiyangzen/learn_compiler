# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-hello.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-hello.c`
Purpose: real code for the `hello` half of the absolute-high-PC test pair. It increments global `v` and emits labels spanning the function body.
Important symbols/configuration: `hello_label`, `.hello0`, `.hello1`, external `v`. Dependencies/integration: linked with the debug-only `.S` that references these exact symbols. Risks/study notes: inline asm label names are part of the ABI contract with the companion DWARF file.

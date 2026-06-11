# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-hello-dbg.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-hello-dbg.S`
Purpose: debug-only assembly supplying DWARF for `hello`, specifically using absolute `DW_AT_high_pc` values instead of size-relative form. It also provides a tiny line table keyed to external labels like `HELLO_START`, `.hello0`, `.hello1`, and `HELLO_END`.
Important symbols/configuration: `.debug_info`, `.debug_abbrev`, `.debug_line`; absolute-address low/high PCs in both CU and subprogram DIEs. Dependencies/integration: meant to link against `dw2-abs-hi-pc-hello.c`, which exports the referenced labels. Risks/study notes: this is fragile to label renames and tests GDB’s interpretation of older DWARF high-PC encoding.

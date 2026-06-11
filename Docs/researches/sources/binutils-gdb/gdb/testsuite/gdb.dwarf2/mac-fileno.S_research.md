# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/mac-fileno.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/mac-fileno.S`
Handwritten DWARF2 assembly with one dummy function `func_cu1`, a compile-unit DIE, line table, and a `.debug_macinfo` section intentionally containing bogus file numbers (`2` and `0`). The important configuration is `DW_AT_macro_info` plus malformed `DW_MACINFO_start_file` file indices. Integration role is to verify GDB degrades gracefully on corrupt macro file references; risk is intentional invalidity, so edits must preserve the exact corruption.

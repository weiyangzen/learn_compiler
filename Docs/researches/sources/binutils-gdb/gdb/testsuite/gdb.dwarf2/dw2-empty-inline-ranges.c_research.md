# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-inline-ranges.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-inline-ranges.c`
Similar to the previous file, this one expands the labeled address space to `main_0` through `main_8` while incrementing `global_var`. The extra labels give room for range-list based inline tests, especially empty or split inline ranges. Integration is again as executable scaffolding for synthetic DWARF. One visible quirk is `asm ("main_8: .globl main_9")`, which looks intentionally mismatched and is a likely edge-case worth noticing.

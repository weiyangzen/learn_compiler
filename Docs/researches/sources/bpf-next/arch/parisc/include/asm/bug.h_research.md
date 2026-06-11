# Research: sources/bpf-next/arch/parisc/include/asm/bug.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/bug.h`
PA `BUG()`/`WARN()` implementation using `break` instructions and optional `__bug_table` metadata records, with relative-pointer support when configured. This is binary-interface code for trap decoding and bug-table walking; the main risk is keeping emitted table layout synchronized with `struct bug_entry`.

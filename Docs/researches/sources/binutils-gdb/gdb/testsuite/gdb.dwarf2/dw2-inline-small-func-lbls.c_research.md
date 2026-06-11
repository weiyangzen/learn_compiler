# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func-lbls.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func-lbls.c`
This helper source emits `main_label` and `line_label_1`..`line_label_3` with filler stores to volatile globals. It is address scaffolding for a small-inline-function test using fake line tables or inline annotations. Integration is purely as stable machine-code positions. Study note: unlike the real `dw2-inline-small-func.c`, this file’s semantics are irrelevant; only labels and instruction spacing matter.

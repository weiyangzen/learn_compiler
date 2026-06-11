# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-line-unknown-extended-opcode.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-line-unknown-extended-opcode.c`
Purpose is a minimal executable skeleton for a line-table parser test involving an unknown extended opcode. Important code symbols are `foo`, `main_label`, and `main_label_2`, with a single call to `foo`. Integration role is to provide concrete addresses while a companion-generated line program injects the unknown opcode. Study note: because the source is trivial, any interesting behavior will come from the line table, not control flow.

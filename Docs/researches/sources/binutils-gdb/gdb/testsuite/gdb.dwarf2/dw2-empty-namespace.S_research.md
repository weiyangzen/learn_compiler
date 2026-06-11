# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-namespace.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-namespace.S`
Purpose is to test a namespace DIE whose `DW_AT_name` is `"::"`, matching odd older G++ output. Key symbols are the data variable `var`, a CU with base type `int`, a `DW_TAG_namespace`, and a nested variable DIE with `DW_OP_addr` location. Integration role is namespace-name parsing and scope lookup. Study note: the file is tiny but good for examining how a debugger distinguishes an empty/global namespace name from a malformed one.

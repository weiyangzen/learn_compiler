# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3.s`
Larger non-contiguous memory scenario combining boot code, multiple vector tables, handlers, and code sections. Symbols `bootloader`, `vector_table1/3`, `code2/3/4`, and `foo` span `.boot`, `.vectors`, and `.code.*`. Integration role is stressing region assignment, duplicated section names, and branch connectivity. Study note: one `.vectors` declaration omits explicit attributes, which is part of the test.

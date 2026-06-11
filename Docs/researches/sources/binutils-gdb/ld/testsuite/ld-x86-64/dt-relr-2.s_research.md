# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-2.s`
Expanded DT_RELR test defining `func1`, `func2`, `func3` and adding another PLT call. Like the previous file, it emits writable pointers to `data1` and `__ehdr_start`. Purpose is likely comparing RELR packing with more symbol diversity and call relocations present. Study note: code symbols are globals to influence dynamic symbol tables too.

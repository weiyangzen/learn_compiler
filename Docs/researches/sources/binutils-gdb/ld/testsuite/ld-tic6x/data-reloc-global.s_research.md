# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global.s`
Full C6x global data-relocation coverage file. It emits word/half/byte references with extreme-valued symbols and addends, including `s80000000+0x80000000`. Integration is low-level absolute relocation correctness and overflow behavior. Study note: symbol names encode expected numeric edge cases.

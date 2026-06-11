# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-1.s`
Multi-section code-placement fixture for non-contiguous memory layouts. Functions `code1`..`code4` chain calls across `.code.1`..`.code.4`, with comments indicating intended memory regions RAML/RAMU/RAMZ. Integration role is linker script/memory-region placement and branch reachability testing. Risk/study: section names and sizes are the key inputs.

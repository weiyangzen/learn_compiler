# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global.s`
Full C6x immediate-relocation test using `mvkl`/`mvkh` and `mvk` against extreme-valued globals and addends. Purpose is to validate low/high-half relocation splitting and signed 16-bit immediate cases. Integration is core absolute relocation behavior for the TI backend/linker. Risk/study: filenames and symbol names encode the numeric edge each instruction targets.

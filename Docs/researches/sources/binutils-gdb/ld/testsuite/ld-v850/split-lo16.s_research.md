# Research: sources/binutils-gdb/ld/testsuite/ld-v850/split-lo16.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-v850/split-lo16.s`
V850 relocation-splitting test for `hi()/lo()` pairs, especially `lo16` carry/no-carry cases. It emits `movhi/addi/ld.bu` sequences against symbols like `lo16_nocarry`, `split_lo16_carry`, and `odd`, with and without addends. Integration checks that linker splits low 16-bit relocations consistently when instructions are separated. Risk/study: the distinction between ordinary and `split_` symbols is the point.

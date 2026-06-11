# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-align-ilp32.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-align-ilp32.s`
ILP32 `DT_RELR` packing fixture with many differently aligned `.word foo` relative relocations. Labels like `double_*`, `single_*`, and `big` create runs the linker can or cannot compress. Integration role is RELR encoder/decoder correctness under 32-bit entries. Risk/study: padding bytes deliberately break alignment patterns.

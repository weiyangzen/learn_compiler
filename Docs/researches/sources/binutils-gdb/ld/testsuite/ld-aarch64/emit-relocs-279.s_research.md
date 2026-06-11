# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-279.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-279.s`
TBZ/TBNZ branch-bit relocation fixture. It uses `tbz`/`tbnz` to `target` and `target2` with addends, covering bit-test branch relocation emission. Risk/study: one operand uses out-of-range bit indices (`40`, `56`) to probe assembler/linker acceptance semantics.

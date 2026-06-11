# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-fp-stub-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-fp-stub-1.s`
Purpose: Tests generated call stub for invoking a floating-point function from MIPS16 code. Important symbols/config: explicit `__call_stub_fp_foo`, FP register moves `mtc1/mfc1`, MIPS16 `main` calling `foo`. Integration/risk/study: ABI translation between integer-argument registers and FP calling convention is the core issue.

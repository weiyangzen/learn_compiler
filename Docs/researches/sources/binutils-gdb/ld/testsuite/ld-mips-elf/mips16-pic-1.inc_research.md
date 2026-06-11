# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1.inc

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-1.inc`
Purpose: Macro library for MIPS16 PIC/local-stub test families. Important symbols/config: stub constructors `stub/lstub/hstub/gstub`, address-load macros `la_noshared` and `la_shared`, PIC prologue/call/epilogue helpers, `callpic` and `jals`. Integration/risk/study: central to understanding files `1a/1b/2a/2b`; it encodes when local vs hidden vs global stubs should be dynamic or direct.

# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-non-address-bits.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-non-address-bits.c`
Purpose: minimal pointer fixture for tests about non-address bits in AArch64 pointers. Important symbols: static `long l`, static pointer `l_ptr = &l`, and `main` returning `*l_ptr`. Integration/risk/study: the file itself does not set tagged/high-bit metadata, so its usefulness depends on debugger-side address masking or externally modified pointer state.

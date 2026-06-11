# Research: sources/binutils-gdb/gold/testsuite/ifunc-sel.h

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifunc-sel.h`
Purpose: shared helper for ELF IFUNC tests. Important APIs are inline selectors `ifunc_sel` and `ifunc_one`; non-PowerPC versions dispatch on hidden global `global`, while PowerPC uses inline asm to avoid unrelocated GOT entries during IFUNC resolution. Integration role is central: many test objects build STT_GNU_IFUNC resolvers on top of these helpers. Risk/study: PowerPC path is intentionally nonportable and documents loader-order constraints in detail.

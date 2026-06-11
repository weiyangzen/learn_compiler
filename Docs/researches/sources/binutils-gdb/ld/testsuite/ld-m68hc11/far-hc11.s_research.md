# Research: sources/binutils-gdb/ld/testsuite/ld-m68hc11/far-hc11.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/far-hc11.s`
Purpose: Comprehensive HC11 far-call trampoline test. Important symbols/config: `_far_bar`, `_far_foo`, `_far_no_tramp`, helper trampolines `__far_trampoline` and `__call_a16`, banked sections `.bank1`..`.bank3`. Integration/risk/study: validates generated trampolines, register preservation, and uniqueness of trampolines for banked far symbols.

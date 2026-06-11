# Research: sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames-err.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames-err.s`
Purpose: negative CFI testcase for invalid S/390 register names in `.cfi_register`. Symbols/config: `.cfi_startproc`/`.cfi_endproc`; bad GR/FPR/VR/AR destination names like `r16`, `f16`, `v32`, `a16`, with and without `%`. Dependencies/integration: CFI parser must validate architecture-specific regname bounds. Risks/study: precise user-facing diagnostic test.

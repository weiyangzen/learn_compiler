# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/weakref32.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/weakref32.s`
Purpose: 32-bit RISC-V weak-reference test for an optionally undefined function `f`. Important sequence: absolute `%hi/%lo` check, `lla` check, null tests, call/tail-call, 32-bit stack save/restore with `sw`/`lw`, and `.weak f`. Integration role: verifies that unresolved weak function references resolve to zero in both absolute and PC-relative forms and that the linker does not force a hard undefined error. Risk: ABI-width details matter; this is specifically the 32-bit variant.

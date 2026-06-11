# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-uintr.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-uintr.s`
Smoke test for 64-bit user interrupt instructions: `uiret`, `testui`, `clui`, `stui`, and `senduipi` with different GPRs. `_start` exists only to host the mnemonics; integration is opcode-table coverage for recent ISA additions. Risk: no negative or Intel-syntax coverage, so this only proves basic acceptance.

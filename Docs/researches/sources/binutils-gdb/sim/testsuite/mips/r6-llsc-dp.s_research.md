# Research: sources/binutils-gdb/sim/testsuite/mips/r6-llsc-dp.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-llsc-dp.s`
- Purpose/config: MIPS64r6 paired load-linked/store-conditional test for doubleword pairs (`lldp/scdp`) and word pairs (`llwp/scwp`). Data is aligned to 16 bytes and followed by an endian marker (`end_check`).
- Key symbols/deps/integration/risks: uses `checkpair_dword`, `checkpair_qword`, and `check32` from included utilities to validate both reservation success and written memory image. Integration role is LL/SC pair semantics and endianness handling; risk is that correctness depends on the helper macros’ endian-dispatch logic, not just the instructions under test.

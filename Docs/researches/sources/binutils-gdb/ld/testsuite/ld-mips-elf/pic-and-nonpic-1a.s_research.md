# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a.s`
Classic MIPS16 mixed PIC testcase: `f1` calls `f3` from a PIC function while `f3` is `.set mips16` and computes `_gp_disp`. Integration role is ISA/PIC interworking. Risk: MIPS16 call stubs and GP setup correctness.

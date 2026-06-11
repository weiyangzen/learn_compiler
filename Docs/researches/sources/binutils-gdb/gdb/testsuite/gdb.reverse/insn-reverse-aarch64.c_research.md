# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-aarch64.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-aarch64.c`
Arch-specific partial implementation for the generic `insn-reverse.c` harness, defining `testcases[]` of AArch64/NEON instruction snippets (`ld1`, `ins`, `bic`, `fmla`, `smlal`, `fcvtzs`). It depends on `testcase_ftype` from the harness and `arm_neon.h`; risk is strict architecture/toolchain coupling.

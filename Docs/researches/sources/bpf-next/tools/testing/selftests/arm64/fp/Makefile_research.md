# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/Makefile`
Purpose: build rules for the arm64 floating-point/SVE/SME selftest suite. Important configuration is the long `TEST_GEN_PROGS`/`TEST_GEN_PROGS_EXTENDED` lists, extra clean targets, and several custom compile/link rules using `-nostdlib` or nolibc for low-level tests like `fp-pidbench`, `fpsimd-test`, `za-fork`, `zt-test`, and helpers like `rdvl.o`. Integration role: packages many architecture-state tests with the exact runtime model each requires. Study note: several binaries are raw assembly programs where avoiding libc is part of the test isolation.

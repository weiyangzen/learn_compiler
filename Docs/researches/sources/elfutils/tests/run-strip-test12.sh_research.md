# Research: sources/elfutils/tests/run-strip-test12.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-test12.sh`
Purpose: riscv64-specific wrapper for the shared strip test harness with `testfile-riscv64` and `testfile-riscv64-s`. It adds cross-architecture coverage for strip semantics without duplicating logic. Risk is minimal in the wrapper itself; failures should be traced into `run-strip-test.sh` or the underlying toolchain behavior on RISC-V ELF.

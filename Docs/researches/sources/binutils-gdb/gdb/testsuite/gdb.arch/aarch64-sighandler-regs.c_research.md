# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sighandler-regs.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sighandler-regs.c`
Purpose: clobbers large sets of GP/FP/SVE registers before and during a signal handler to test signal-frame register preservation. Important symbols: macro families `OVERWRITE_GP_REGS`, `OVERWRITE_FP_REGS`, optional `OVERWRITE_P_REGS`, `handler(int)`, and `main` that triggers `SIGILL` via `.inst 0x06000000`; dependencies are AArch64 SIMD/SVE support and POSIX signals. Integration/risk/study: this is a dense register-state fixture for debugger comparisons between interrupted context and handler context; risks are compile-time variability under `SVE` and strong assembler/hardware coupling.

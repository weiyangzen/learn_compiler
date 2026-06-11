# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sve-sigunwind.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sve-sigunwind.c`
Purpose: test unwinding SVE registers from a signal frame when the signal handler changes vector length and register contents. Important symbols: `second_vl`, `initialize_sve_state_main` (fills `z0..z31` with `0xff`, predicates true), `initialize_sve_state_sighandler` (fills with `0xfe`, predicates false), `set_vl`, and `sighandler`; `main` parses `<first vl> <second vl>`, sets the first VL, forces kernel SVE context saving with an SVE store, installs an `SA_SIGINFO` handler, then sends `SIGUSR1` to itself. Dependencies: Linux `prctl(PR_SVE_SET_VL)`, signals, and SVE-capable toolchain/kernel. Integration role: gives GDB both interrupted-thread and handler-frame SVE states to unwind and compare. Risks/study notes: no explicit HWCAP check here; `sigaction` is not zero-initialized; `printf`/`prctl` in the handler are test-only, not async-signal-safe production code.

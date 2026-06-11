# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-tar.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-tar.c`
Purpose: selftest for ptrace access to TAR/PPR/DSCR while a transaction is suspended (`tsuspend.`). The child (`tm_spd_tar`) seeds checkpointed values (`TAR_1`/`PPR_1`/`DSCR_1`), speculative running values (`*_2`), then suspended values (`*_3`), waits for the parent, resumes, and expects abort/restart behavior to expose modified checkpointed state. Important symbols are the shared-memory flags `cptr[0..2]`, `wait_parent()`, `trace_tm_spd_tar()`, and helpers from `ptrace.h`/`ptrace-tar.h` such as `show_tar_registers()`, `show_tm_checkpointed_state()`, `write_ckpt_tar_registers()`, and `validate_tar_registers()`. Integration role: validates kernel regset ABI for both live TM-suspended state and checkpointed TM state via `PTRACE_GETREGSET`/`SETREGSET`. Risks/study notes: heavy inline asm and retry-on-abort flow (`goto trans`) make control flow subtle; correctness depends on HTM availability and exact SPR semantics, and the test assumes abort after ptrace intervention will restore user-visible SPRs to the checkpoint values written by the tracer.

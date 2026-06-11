# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spr.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spr.c`
Purpose: validates TM SPR regset exposure for `TFHAR`, `TEXASR`, and `TFIAR` through ptrace. The child computes an expected `tfhar` from link-register-relative control flow, enters a transaction, suspends, signals the parent, then spins until abort; the parent reads `struct tm_spr_regs` via `show_tm_spr()`. Important symbols: `struct shared`, `validate_tm_spr()`, `TM_KVM_SCHED`, `tfhar`, and dual shared-memory channels (`shm_id`, `shm_id1`) for data and synchronization. Integration role: checks the `NT_PPC_TM_SPR` regset ABI and one special case where `TFIAR` may be zero for the `TM_KVM_SCHED` TEXASR pattern. Risks/study notes: the `tfhar += 12` adjustment is architecture-instruction-layout dependent and worth tracing carefully; the busy loop plus forced branch-to-self ensures an abort path but makes reasoning about exact failure causes kernel-sensitive.

# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-gpr.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-gpr.c`
Purpose: ptrace test for GPR/FPR access while a transaction is suspended. Important symbols/config: `tm_spd_gpr()` uses `tbegin`, `tsuspend`, helper `wait_parent()`, and checkpoint/live register patterns; `trace_tm_spd_gpr()` verifies suspended live state vs checkpointed state before modifying checkpointed regs. Integration role: complements `ptrace-tm-gpr.c` by covering the suspended-transaction register model. Risks/study notes: synchronization and TM suspend/resume ordering are delicate, so flakes here would merit checking both ptrace and TM runtime assumptions.

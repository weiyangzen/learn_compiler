# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-gpr.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-gpr.c`
Purpose: ptrace test for GPR/FPR access inside a transactional-memory checkpointed context. Important symbols/config: inline asm transaction in `tm_gpr()`, checkpoint vs live register loads, `trace_tm_gpr()` reading both normal and checkpointed GPR/FPR state and then writing checkpointed replacements. Integration role: validates TM-specific ptrace register views and mutation paths. Risks/study notes: requires real HTM support and skips synthetic HTM; failures can come from TM state transitions as much as ptrace.

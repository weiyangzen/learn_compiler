# Research: sources/bpf-next/arch/um/kernel/exec.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/exec.c`
- Purpose: UML exec/thread register reset helpers.
- Important symbols: `flush_thread()` and `start_thread()`.
- Dependencies/integration: uses `arch_flush_thread()`, `get_safe_registers()`, and UML pt-reg accessors.
- Risks/study notes: `flush_thread()` refreshes both GP and FP registers from a safe baseline; `start_thread()` also clears `TIF_SINGLESTEP`.

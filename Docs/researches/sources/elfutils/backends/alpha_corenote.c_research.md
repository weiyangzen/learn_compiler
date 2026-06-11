# Research: sources/elfutils/backends/alpha_corenote.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/alpha_corenote.c`
Purpose: describes Alpha Linux core-note register layouts for general and FP registers, then defers parsing to `linux-core-note.c`. `prstatus_regs` maps GPRs, PC, and the `unique` register; `fpregset_regs` maps FP regs.

Dependencies: ELF note parsing infrastructure and fixed ABI offsets. Integration role: core-dump decoding for Alpha targets.

Risks/study notes: comments/header say “PowerPC specific core note handling,” which is stale and misleading. Otherwise the file is data-driven and offset-sensitive.

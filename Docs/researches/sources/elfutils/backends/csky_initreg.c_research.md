# Research: sources/elfutils/backends/csky_initreg.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/csky_initreg.c`
Purpose: obtains live C-SKY register state via `PTRACE_GETREGSET` and maps kernel `pt_regs` fields into a 38-slot DWARF register array, with a separate `setfunc(-1, ...)` call for PC. It handles general regs, LR/SP, TLS, HI/LO, and PC.

Dependencies: Linux C-SKY ptrace/procfs headers and backend `setfunc` contract. Integration role: seeds register state for live-process inspection on C-SKY.

Risks/study notes: the mapping is hand-written and non-contiguous; comments contain a typo (`r ~ r13`). The code calls `setfunc` for PC and then again for the full array including PC slot 32, so duplicate setting is deliberate or accidental and worth checking.

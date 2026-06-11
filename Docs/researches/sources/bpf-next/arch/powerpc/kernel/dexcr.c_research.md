# Research: sources/bpf-next/arch/powerpc/kernel/dexcr.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dexcr.c`
- Purpose: task-local control for POWER ISA 3.1 `DEXCR` execution controls via prctl.
- Important symbols: `init_task_dexcr()`, `DEXCR_PRCTL_EDITABLE`, `prctl_to_aspect()`, `get_dexcr_prctl()`, `set_dexcr_prctl()`.
- Dependencies: early CPU feature detection (`CPU_FTR_ARCH_31`), task thread state field `dexcr_onexec`, SPR `DEXCR`, capability checks, and PR_PPC_DEXCR* UAPI constants.
- Integration role: snapshots the initial per-task `DEXCR` default on boot, exposes current/on-exec state, and lets userspace edit only a limited safe subset of DEXCR bits.
- Risks/study notes: `set_dexcr_prctl()` writes the live CPU SPR immediately and separately tracks `onexec`; `NPHIE` clear-on-exec is privileged to prevent unprivileged weakening of setuid security properties.

# Research: sources/bpf-next/arch/sparc/kernel/ttable_64.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/ttable_64.S`
- Purpose: defines the sparc64 TL0/TL1 trap tables, including normal faults, MMU miss/protection paths, IRQs, mondos, syscalls, probe traps, and machine-check placeholders.
- Important symbols/config: exported vector labels `tl0_icpe`, `tl1_icpe`, `tl0_fecc`, `tl0_cee`, `tl0_iae`, `tl0_dae`, etc.; `CONFIG_SMP`, `CONFIG_KGDB`, and included miss/prot fragments (`itlb_miss.S`, `dtlb_miss.S`, `dtlb_prot.S`).
- Dependencies/integration: `cheetah_ecache_flush_init()` in `traps_64.c` patches several of these labels at runtime; sun4v miss handlers and probe traps align with C code in `uprobes.c` and trap helpers in `traps_64.c`.
- Risks/study notes: trap numbers, save/no-save variants, and TL1 behavior must stay synchronized with `pt_regs`, notifier types, and runtime vector patching. The exported trap-vector symbols are not optional bookkeeping; they are patch targets.

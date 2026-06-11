# Research: sources/bpf-next/arch/powerpc/mm/book3s32/mmu_context.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/mmu_context.c`
Implements 32-bit context/VSID allocation using a bitmap of `LAST_CONTEXT` IDs. `__init_new_context()`, `init_new_context()`, `destroy_context()`, `mmu_context_init()`, and `switch_mmu_context()` allocate IDs, derive `sr0`/VSID state, honor KUEP/KUAP bits, optionally expose `next->pgd` through `abatron_pteptrs`, and on no-HPTE hardware write `SDR1` from the PGD. Integration is tight with task switch code and `update_user_segments()`, and the main risk is exhaustion or reuse races if context free paths are not executed with the documented preemption constraints.

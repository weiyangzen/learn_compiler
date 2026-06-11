# Research: sources/bpf-next/arch/powerpc/kernel/switch.S

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/switch.S`
- Purpose: low-level task context switch routine for PPC32/PPC64, including optional branch-cache flushing, stream cancellation, PACA/current updates, and hash-SLB stack pinning.
- Important symbols/config: `_switch`, `do_switch_32`, `do_switch_64`, `flush_branch_caches`, `pin_stack_slb`, `STOP_STREAMS`, `FLUSH_COUNT_CACHE`. Controlled by `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_STACKPROTECTOR`.
- Dependencies: stack/frame offsets from asm headers, PACA layout, MMU feature fixups, KUAP checks, and scheduler assumptions about switch ordering/barriers.
- Integration role: architecture core context switch implementation called by the scheduler. Saves callee-saved state to the outgoing kernel stack and restores it from the incoming one.
- Risks: extremely sensitive to calling convention, stack layout, PACA offsets, and MMU mode. The comments document SMP/MMIO ordering assumptions that must stay aligned with scheduler barriers.
- Study notes: PPC64 path does substantially more than PPC32: PACA current/canary setup, branch cache flushing, explicit stream stop, and optional stack SLB bolting.

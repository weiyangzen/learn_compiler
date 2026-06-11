# Research: sources/bpf-next/arch/sparc/include/asm/mmu_context_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mmu_context_64.h`
- Purpose: sparc64 MMU context allocation and switch logic, including inline fast paths.
- Key symbols/config: global context allocator state, `get_new_mmu_context()`, `__tsb_context_switch()`, `tsb_context_switch_ctx()`, `tsb_grow()`, `smp_tsb_sync()`, `load_secondary_context`, inline `switch_mm()`, ADI save/restore hooks, and `mm_untag_mask()`.
- Dependencies/integration: ties together `mm->context`, TSB hardware programming, CPU masks, TLB flushing, and ADI thread state.
- Risks/study notes: the long comment in `switch_mm()` documents a real stale-TSB race and explains why the code always reloads secondary context/TSB state. This header contains nontrivial logic, not just declarations, so it is core study material.

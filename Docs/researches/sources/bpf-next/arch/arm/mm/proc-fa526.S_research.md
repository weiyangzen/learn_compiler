# Research: sources/bpf-next/arch/arm/mm/proc-fa526.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-fa526.S`
- Purpose: Faraday FA526 MMU backend with custom branch target buffer and scratchpad handling.
- Key symbols/config: `cpu_fa526_switch_mm` flushes BTB and prefetch state, `cpu_fa526_set_pte_ext`, `__fa526_setup` enables ECR, invalidates IScratchpad RAM, and loads domain access `0x1f`.
- Dependencies/integration: Uses `fa_tlb_fns`, `fa_user_fns`, `fa_cache_fns`, `legacy_pabort`, and ARMv3-style PTE encoding.
- Risks/study notes: This file is less template-like than the ARM9 files; BTB invalidation and extra CP15 operations are the architecture-specific details to preserve.

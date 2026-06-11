# Research: sources/bpf-next/arch/arm64/include/asm/mmu_context.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mmu_context.h`
- Purpose: arm64 process address-space switch logic: TTBR0 management, idmap install/uninstall, ASID/context switching, saved PAN TTBR state, and pkey-related helpers.
- Key symbols/config: `cpu_set_reserved_ttbr0*()`, `cpu_{install,uninstall}_idmap()`, `cpu_install_ttbr0()`, `switch_mm()`, `init_new_context()`, `update_saved_ttbr0()`, `arch_vma_access_permitted()`, and `mm_untag_mask()`.
- Integration/risk/study: depends on scheduler, pgtable, TLB, GCS, pkeys, and cpufeatures; this is highly ordering-sensitive code where barriers/ISBs and reserved page tables prevent speculative or stale-TLB hazards.

# Research: sources/bpf-next/arch/arm/mm/proc-arm920.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm920.S`
- Purpose: ARM920T MMU backend with full cache/TLB/DMA routines plus suspend/resume support.
- Key symbols/config: `arm920_*` maintenance routines, `cpu_arm920_switch_mm`, `cpu_arm920_set_pte_ext`, `cpu_arm920_do_suspend/resume`, `arm920_crval`. `CONFIG_CPU_DCACHE_WRITETHROUGH` swaps in simpler invalidate-only paths.
- Dependencies/integration: Uses `v4wbi_tlb_fns`, `v4wb_user_fns`, `legacy_pabort`, and `cpu_resume_mmu` for suspend recovery.
- Risks/study notes: Write-through vs write-back configuration changes almost every DMA/cache path, so bugs tend to be config-specific. Cache geometry constants are embedded in index loops.

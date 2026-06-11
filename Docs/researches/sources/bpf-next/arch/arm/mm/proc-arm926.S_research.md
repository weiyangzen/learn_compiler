# Research: sources/bpf-next/arch/arm/mm/proc-arm926.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm926.S`
- Purpose: ARM926EJ-S backend, the common ARMv5TEJ MMU/cache implementation with suspend support.
- Key symbols/config: `arm926_*`, `cpu_arm926_switch_mm`, `cpu_arm926_set_pte_ext`, suspend/resume helpers, `arm926_crval`. Idle path temporarily disables I-cache and FIQ-masks around WFI.
- Dependencies/integration: Uses `v5tj_early_abort`, `legacy_pabort`, `v4wbi_tlb_fns`, `v4wb_user_fns`, and `cpu_resume_mmu`.
- Risks/study notes: Like ARM925, write-through changes coherence behavior significantly. The idle sequence’s CPSR manipulation is architecture-sensitive and easy to misunderstand when debugging low-power hangs.

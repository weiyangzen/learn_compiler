# Research: sources/bpf-next/arch/arm/mm/proc-arm720.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm720.S`
- Purpose: ARM710/720 processor support for older v4T MMU CPUs, including per-CPU proc-info generation macro.
- Key symbols/config: mostly no-op init/idle helpers, `cpu_arm720_switch_mm`, `cpu_arm720_set_pte_ext`, `__arm710_setup`, `__arm720_setup`, `arm720_proc_info` macro.
- Dependencies/integration: Uses `v4_tlb_fns`, `v4wt_user_fns`, `v4_cache_fns`, and `legacy_pabort`; CPU records are emitted for both ARM710T and ARM720T.
- Risks/study notes: This file mixes two closely related CPUs in one source; the proc-info macro is the main integration artifact to track.

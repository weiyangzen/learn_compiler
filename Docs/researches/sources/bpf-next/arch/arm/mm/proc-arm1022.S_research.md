# Research: sources/bpf-next/arch/arm/mm/proc-arm1022.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm1022.S`
- Purpose: ARM1022E CPU backend, again in the same template family as ARM1020E.
- Key symbols/config: `cpu_arm1022_*`, `arm1022_*`, `__arm1022_setup`, `arm1022_crval`, `__arm1022_proc_info`.
- Dependencies/integration: Uses `v4wbi_tlb_fns`, `v4wb_user_fns`, `legacy_pabort`, and the shared processor-function table machinery.
- Risks/study notes: Hardcoded cache geometry and direct CP15 loops dominate behavior. The file is mostly table/maintenance glue; study it together with `proc-macros.S` to decode `armv3_set_pte_ext`.

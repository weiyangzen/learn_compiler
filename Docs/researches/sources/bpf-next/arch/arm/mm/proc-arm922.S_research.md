# Research: sources/bpf-next/arch/arm/mm/proc-arm922.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm922.S`
- Purpose: ARM922T backend, structurally close to ARM920 but with smaller D-cache geometry.
- Key symbols/config: `CACHE_DSEGMENTS 4`, `CACHE_DLIMIT 8192`, `arm922_*` routines, `arm922_crval`, `__arm922_proc_info`.
- Dependencies/integration: Same ARM9 MMU integration pattern as ARM920, including `legacy_pabort` and v4 write-back helper tables.
- Risks/study notes: Comments already note uncertainty around `CACHE_DLIMIT`, which is a hint that range-vs-whole-cache thresholds were empirical and worth treating carefully.

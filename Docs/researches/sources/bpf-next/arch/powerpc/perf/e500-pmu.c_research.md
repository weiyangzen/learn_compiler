# Research: sources/bpf-next/arch/powerpc/perf/e500-pmu.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/e500-pmu.c`
Purpose: family descriptor for e500/e500mc/e5500 PMUs layered on `core-fsl-emb.c`.

Important symbols/configuration: `e500_generic_events[]` and `e500_cache_events[][][]` define perf generic/cache translations; `num_events` defaults to 128 and expands to 256 for e500mc/e5500; `e500_xlate_event()` validates event IDs and permits threshold fields only for events `76..81`, marking them `FSL_EMB_EVENT_RESTRICTED`; `e500_pmu` sets `n_counter=4`, `n_restricted=2`.

Dependencies/integration: selected by `init_e500_pmu()` after checking `PVR_VER`, then registered through `register_fsl_emb_pmu()`.

Risks: threshold encoding is narrowly accepted and silently invalid for other events; generic cache mappings are approximate, especially LL and TLB interpretations, so perf semantics are not exact hardware taxonomy matches.

Study notes: most of the file is event taxonomy, not runtime logic. The restricted/threshold event handling is the key special case.

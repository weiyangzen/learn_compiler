# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.c`
- Purpose: DCN42 PMO policy specialized to VBlank-only p-state strategies for 1-4 display cases.
- Important symbols: four static `dcn42_strategy_list_*_display` arrays, `pmo_dcn42_initialize`, `pmo_dcn42_test_for_pstate_support`.
- Dependencies: uses PMO scratch/init storage shaped like DCN4 PMO (`pmo_dcn4` fields), `dml2_pmo_dcn4_fams2.h` expansion helpers, and helper functions `dcn4_get_minimum_reserved_time_us_for_planes` / `dcn4_get_vactive_pstate_margin`.
- Integration role: narrows DCN42 behavior to simple VBlank strategies while reusing the DCN4 strategy-expansion infrastructure.
- Risks/study notes: comments explicitly say DCN42 does not support FAMS features like SubVP/DRR, yet initialization still routes through the FAMS2 expansion function; this seems intentional reuse, but worth validating. Test logic rejects any non-`vblank` candidate method, so mixed strategies are not supported here.

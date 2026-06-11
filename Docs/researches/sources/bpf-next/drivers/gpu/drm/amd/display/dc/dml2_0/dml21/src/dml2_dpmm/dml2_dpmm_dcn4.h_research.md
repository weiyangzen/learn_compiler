# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.h`
- Purpose: declarations for DCN4-family DPMM functions.
- Important symbols: `dpmm_dcn3_map_mode_to_soc_dpm`, `dpmm_dcn4_map_mode_to_soc_dpm`, `dpmm_dcn4_map_watermarks`, `dpmm_dcn42_map_watermarks`.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: backend API used by the DPMM factory.
- Risks/study notes: naming is historical/mixed; DCN4 factory still routes some projects to `dpmm_dcn3_map_mode_to_soc_dpm`.

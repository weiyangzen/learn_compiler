# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.c`
Purpose: DCN3.5 DSC backend reusing most DCN2.0 logic but swapping the enable path and capability sourcing model. Key symbols: `dcn35_dsc_funcs`, `dsc35_construct`, `dsc35_enable`, `dsc35_get_single_enc_caps`, `dsc35_set_fgcg`; unlike DCN2.0 it exposes `dsc_get_single_enc_caps` so global caps are built in common code from DSCCLK and engine count. Dependencies/integration: depends on `dcn20` helpers for validation/config/PPS, and on common `dc_dsc.c` logic to aggregate single-engine caps across ODM/engine count. Risks/study notes: `dsc35_enable` explicitly repairs memory power-control state before enabling due to idle-exit instability; throughput now scales from runtime `max_dscclk_khz`, so clock manager correctness directly affects advertised DSC feasibility.

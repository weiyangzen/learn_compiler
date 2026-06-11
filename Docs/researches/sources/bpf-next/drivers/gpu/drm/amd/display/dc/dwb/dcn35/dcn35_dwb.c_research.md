# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.c`
Purpose: DCN3.5 DWB variant that reuses DCN3.0 logic and adds FGCG control. Key symbols: `dcn35_dwbc_construct` and `dcn35_dwbc_set_fgcg`. Dependencies/integration: thin wrapper over `dcn30_dwbc_construct`, with shift/mask casting to the DCN3.0 layout plus one extra field. Study note: like the DCN3.5 DSC path, this file shows minimal functional drift and mostly power-management augmentation.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/Makefile

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/Makefile`
Purpose: build manifest for Display Writeback sources in DC FP-enabled builds. Important configuration: only under `CONFIG_DRM_AMD_DC_FP`, it adds DCN30 objects (`dcn30_dwb.o`, `dcn30_dwb_cm.o`) and DCN35 object (`dcn35_dwb.o`) to `AMD_DISPLAY_FILES`. Integration role: ties the DWB subsystem into the larger AMD display build. Study note: no DCN4 DWB sources are listed here in the provided subset.

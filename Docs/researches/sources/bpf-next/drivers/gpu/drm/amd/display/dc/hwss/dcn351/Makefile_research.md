# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/Makefile

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/Makefile`
- Purpose: build manifest for the DCN3.5.1 sequencer objects.
- Important symbols/configuration: `DCN351 = dcn351_hwseq.o dcn351_init.o`; those objects are appended to `AMD_DISPLAY_FILES` through `AMD_DAL_DCN351`.
- Dependencies/integration: ties the generation-specific implementation into the larger AMD display build using `$(AMDDALPATH)` path expansion.
- Risks/study notes: the prefix path here is `$(AMDDALPATH)/dc/dcn351/` while the manifest location is under `dc/hwss/dcn351/`; this may be correct via upstream make layout, but it is a path convention worth confirming when debugging build inclusion.

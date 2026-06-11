# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/Makefile

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/Makefile`
- Purpose: Build manifest for DCN31-specific display components.
- Important symbols/configuration: `DCN31 = dcn31_panel_cntl.o dcn31_apg.o dcn31_afmt.o dcn31_vpg.o`; the prefixed list is appended into `AMD_DISPLAY_FILES`.
- Dependencies/integration: Collects panel control plus audio packet generator/formatter and VPG support for DCN31.
- Risks/study notes: Build composition shows DCN31 reuses other generations for some pieces and provides new wrappers for low-power/audio/panel behavior.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/Makefile

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/Makefile`
- Purpose: Build manifest for the DCN301 display block subset.
- Important symbols/configuration: `DCN301 = dcn301_panel_cntl.o`; `AMD_DAL_DCN301` prefixes object path under `$(AMDDALPATH)/dc/dcn301/`; `AMD_DISPLAY_FILES += ...` contributes it to the global AMD display build.
- Dependencies/integration: Only `dcn301_panel_cntl.o` is built from this directory in the shown subset.
- Risks/study notes: Very small surface area; changes here directly affect whether DCN301 panel control code is linked.

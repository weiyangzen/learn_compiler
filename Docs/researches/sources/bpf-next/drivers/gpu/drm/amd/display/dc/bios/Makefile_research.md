# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/Makefile

Source group: `group-001378-3910b5ccad3f`
Grouped report: `Docs/researches/groups/group-001378-3910b5ccad3f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/Makefile`
- Purpose: registers the DC BIOS parser/command-table objects with the AMD display build.
- Important symbols/configuration: `BIOS` lists common parser objects; `AMD_DAL_BIOS = $(addprefix $(AMDDALPATH)/dc/bios/,$(BIOS))`; `AMD_DISPLAY_FILES += $(AMD_DAL_BIOS)` injects them into the broader driver build; `CONFIG_DRM_AMD_DC_SI` gates the DCE6 helper object.
- Dependencies: relies on higher-level Kbuild variables `AMDDALPATH` and `AMD_DISPLAY_FILES`, plus subdirectory object files under `dc/bios/`, `dc/bios/dce60/`, `dce80/`, `dce110/`, and `dce112/`.
- Integration role: this file is the linkage point that decides which BIOS parsing backends are compiled into the display component. It also encodes generation-specific helper selection policy.
- Configuration notes: DCE8, DCE110, and DCE112 helpers are always appended here; DCE6 support is conditional and explicitly documented as required for any DCE6.x build.
- Risks: object lists are fully manual, so new parser/helper files must be added here explicitly; comments describe derivation rules, but enforcement is by convention rather than generated dependency logic.
- Study notes: for build-surface research, this file shows that BIOS parsing support is split between common parser code and per-generation command-table helpers.

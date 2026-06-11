# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/Makefile

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/Makefile`
Purpose: build manifest for DAL color module.

Important symbols/configuration: `MOD_COLOR = color_gamma.o color_table.o`, then prefixes with `$(AMDDALPATH)/modules/color/` and appends to `AMD_DISPLAY_FILES`.

Dependencies/integration: ties the color module into the broader AMD display build; no conditional compilation in this snippet.

Risks: none in logic; simple source list.

Study notes: only `color_gamma.c` and `color_table.c` are built from this directory in the provided subset.

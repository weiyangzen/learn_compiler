# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/Makefile

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/Makefile`
- Purpose: build list for the software scaling library (`sspl` / SPL) component.
- Important configuration: `SPL = dc_spl.o dc_spl_scl_filters.o dc_spl_scl_easf_filters.o dc_spl_isharp_filters.o dc_spl_filters.o spl_fixpt31_32.o spl_custom_float.o`, then appended into `AMD_DISPLAY_FILES`.
- Dependencies: kernel AMD display build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: packages the scaler math, filter assets, fixed-point math, and custom-float helpers into the AMD display build.
- Risks: this file is pure aggregation; missing a source here would silently drop scaler functionality at link time.
- Study notes: the split strongly suggests three layers: core scaler math, filter asset tables, and numeric helper libraries.

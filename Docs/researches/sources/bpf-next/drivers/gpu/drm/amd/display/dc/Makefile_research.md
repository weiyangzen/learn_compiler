# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/Makefile

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/Makefile`
- Purpose: Build manifest for the Display Core component and its sub-libraries.
- Important symbols/config: `DC_LIBS` assembles core blocks and conditionally adds DCN/DML/SSPL pieces under `CONFIG_DRM_AMD_DC_FP`; `AMD_DC` expands sub-Makefiles; `FILES` lists top-level `dc/*.o` objects.
- Dependencies/integration: Controls which display core generations and helper libraries are compiled into `AMD_DISPLAY_FILES`.
- Risks/study notes: `CONFIG_DRM_AMD_DC_FP` is a major build gate, affecting both algorithm libraries and feature availability; object lists are split between subdirectories and top-level files, so missing a sub-Makefile update can silently omit code.

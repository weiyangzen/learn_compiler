# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/Makefile

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/Makefile`
- Purpose: build manifest for the DAL link subcomponent.
- Important symbols/configuration: `LINK`, `LINK_ACCESSORIES`, `LINK_HWSS`, `LINK_PROTOCOLS`, and the `AMD_DISPLAY_FILES += ...` aggregations.
- Dependencies: relies on `AMDDALPATH` and `AMD_DISPLAY_FILES` being defined by higher-level makefiles.
- Integration role: explicitly includes `link/accessories/link_dp_trace.o` and `link/accessories/link_dp_cts.o`, so the CTS/trace code in this work item is part of the built display stack.
- Risks/study notes: object lists are hand-maintained; omissions here would silently exclude source files from the driver even if code compiles standalone.

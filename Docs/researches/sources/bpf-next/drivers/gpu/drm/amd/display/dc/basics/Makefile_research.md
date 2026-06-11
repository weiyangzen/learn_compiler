# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/Makefile

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/Makefile`
- Purpose: Build manifest for the `dc/basics` utility layer.
- Important symbols/config: `BASICS` includes fixed-point/math/common support objects such as `fixpt31_32.o`, `custom_float.o`, and `bw_fixed.o`.
- Dependencies/integration: Appends these objects to `AMD_DISPLAY_FILES` via `AMD_DAL_BASICS`; this is foundational code used by higher DC subsystems.
- Risks/study notes: Small but central build list; adding new low-level math helpers requires wiring them here or they never enter the display build.

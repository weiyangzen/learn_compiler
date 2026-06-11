# Research: sources/bpf-next/drivers/gpu/drm/amd/display/Makefile

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/Makefile`
Purpose: top-level Makefile for the AMD display subtree, setting include paths, feature flags, and recursively including sub-Makefiles for DAL/DC-related libraries.

Important symbols/configuration:
- Extensive `subdir-ccflags-y` include path setup for `dc/*`, `modules/*`, and `dmub/inc`.
- `-DBUILD_FEATURE_TIMING_SYNC=0` explicitly disables that feature at compile time.
- `DAL_LIBS` lists included component directories: `amdgpu_dm`, `dc`, `modules/freesync`, `modules/color`, `modules/info_packet`, `modules/power`, `dmub/src`, `modules/hdcp`.
- `AMD_DAL` constructs the list of subordinate Makefiles and `include $(AMD_DAL)` pulls them in.

Dependencies:
- Depends on `RELATIVE_AMD_DISPLAY_PATH` / `FULL_AMD_DISPLAY_PATH` variables being defined by parent build logic.

Integration role:
- Central build orchestrator for the AMD display stack, wiring submodule object lists and shared include visibility.

Risks:
- This build structure is path-sensitive; missing or mis-set `FULL_AMD_DISPLAY_PATH` breaks the subtree.
- The compile-time feature define is easy to miss because it is injected globally rather than through Kconfig.

Study notes:
- This file is the entry point for understanding how display sources are assembled; the sub-Makefiles only contribute object lists.

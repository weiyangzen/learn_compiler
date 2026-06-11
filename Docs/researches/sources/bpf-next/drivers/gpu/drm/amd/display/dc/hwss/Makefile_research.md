# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/Makefile

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/Makefile`
Purpose: Build manifest for the display hardware sequencer (`hwss`) subtree. It conditionally appends per-generation sequencer object files into `AMD_DISPLAY_FILES`.

Important symbols/configuration: Each generation defines `HWSS_*` object lists and `AMD_DAL_HWSS_*` paths via `$(addprefix ...)`, then appends them to `AMD_DISPLAY_FILES`. `CONFIG_DRM_AMD_DC_SI` gates old SI/DCE60 support; `CONFIG_DRM_AMD_DC_FP` gates all DCN-era hwss targets, including `dcn31`, `dcn32`, `dcn35`, `dcn351`, `dcn401`, and `dcn42`.

Dependencies/integration: This file is the build-time integration point connecting generation-specific hw sequencer sources to the wider AMD display driver. The HUBP files above are not listed here because they live in a different subcomponent; this manifest only covers `hwss`.

Risks/study notes: Object inclusion is strictly Kconfig-driven. Missing an object here silently removes generation support from the build even if source files exist.

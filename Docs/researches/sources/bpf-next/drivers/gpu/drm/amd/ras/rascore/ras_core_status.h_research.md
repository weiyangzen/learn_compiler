# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core_status.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core_status.h`
Purpose: shared status-code definitions for the RAS core. Important symbols: `RAS_CORE_NOT_SUPPORTED`, `RAS_CORE_FAIL_*`, `RAS_CORE_GPU_IN_MODE1_RESET`; integration role is cross-module return-code coordination; risk/study note: code often returns these as negative errno-like values (`-RAS_CORE_NOT_SUPPORTED`), so callers must track sign conventions carefully.

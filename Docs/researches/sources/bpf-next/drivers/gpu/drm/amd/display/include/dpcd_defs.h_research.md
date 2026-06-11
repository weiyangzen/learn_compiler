# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/dpcd_defs.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/dpcd_defs.h`
- Purpose: DisplayPort Configuration Data (DPCD) constant/extensions header, supplementing kernel `drm_dp_helper.h`.
- Important symbols/configuration: conditionally defines newer DP/eDP/Panel Replay registers and bits missing from upstream headers, plus enums for revisions, downstream port types, link/video/audio test patterns, training patterns, and PSR sink states.
- Dependencies/integration/risk/study notes: directly tied to the Linux DRM DP helper API and DPCD protocol values. Risks are header-sync issues and duplicate-define maintenance: this file intentionally shadows upstream gaps, so stale local definitions could diverge once the kernel catches up.

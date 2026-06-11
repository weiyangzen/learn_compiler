# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/outp.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/outp.h`
High-level output object wrapper exposing discovery info, acquire state, and helpers for detection, EDID, backlight, LVDS/HDMI/DP operations, MST IDs, and VCPI programming. It depends on `object.h`, `if0012.h`, and DRM DP headers, integrates as the main display-output control surface, and the key risks are protocol sequencing and keeping `or.id/link` acquisition state coherent.

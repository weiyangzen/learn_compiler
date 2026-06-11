# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.h`
This header defines the DRM-side runtime state: `struct vsp1_drm_pipeline` wraps a `vsp1_pipeline` plus output dimensions, BRx-release synchronization, UIF/CRC state, and DU completion callback, while `struct vsp1_drm` owns the per-input crop/compose/zpos/colorspace cache. Study it to understand what atomic update state persists outside the generic entity layer.

# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_vid.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_vid.c`
Programs the VID block that fronts HQVDP output inside the mixer path. `sti_vid_commit()` unmasks the layer, computes output window coordinates from plane state, and loads BT.709 vs BT.601 YCbCr→RGB matrices depending on source height (`VID_MIN_HD_HEIGHT=720`); `sti_vid_disable()` remasks the layer. `sti_vid_init()` enables PSI, sets opacity, and default color controls. Dependencies: called from CRTC flush when the plane descriptor is `STI_HQVDP_0`, and uses VTG coordinate conversion. Risk: only one visible `sti_vid` instance exists in compositor data, so the implementation assumes a single HQVDP/VID pairing.

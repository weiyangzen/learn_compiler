# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_compositor.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_compositor.h`
Defines compositor-wide limits and shared state. Important symbols: `WAIT_NEXT_VSYNC_MS`, `STI_MAX_MIXER=2`, `STI_MAX_VID=1`, `MAX_SUBDEV=9`, `enum sti_compositor_subdev_type`, `struct sti_compositor_data`, and `struct sti_compositor` carrying MMIO base, clocks, resets, mixers, VID blocks, VTGs, and vblank notifier blocks. Integration role: central context passed through `dev_get_drvdata()` by many plane/CRTC helpers. Risk: fixed-size arrays encode hardware assumptions; `STI_MAX_VID` being 1 means code is single-VID-path oriented.

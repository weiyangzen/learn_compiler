# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head907d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head907d.c`
- Purpose: `907d` head backend for newer hardware with output-resource control, larger LUT support, explicit pixel clock registers, and updated base/overlay/cursor/core methods.
- Important symbols: `head907d_or()` programs CRC raster mode, sync polarities, and pixel depth; `head907d_olut()` accepts 256 or 1024 entries and uses interpolated unity-range modes; `head907d_mode()` switches to frequency-in-Hz clock programming. Integration role: base for `head917d` and later CRC-enabled heads. Risk/study note: the hardcoded control word `0x31ec6000 | head->base.index << 25` in `HEAD_SET_CONTROL` is opaque and hardware-specific.

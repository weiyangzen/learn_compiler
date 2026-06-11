# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_compositor.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_compositor.c`
Purpose: compositor component driver that instantiates STI display sub-blocks and binds them into DRM objects. Key data is `stih407_compositor_data`, describing subdevice type/id/MMIO offsets for STiH407. `sti_compositor_bind()` does a two-pass setup: first mixers and VID blocks, then cursor/GDP planes and `sti_crtc_init()`; primary planes are assigned to early CRTCs, overlays later. Probe maps registers, acquires `compo_*`/`pix_*` clocks, shared resets, and `st,vtg` phandles, then joins the component framework. Dependencies: `sti_mixer`, `sti_vid`, `sti_gdp`, `sti_cursor`, `sti_crtc`, `sti_vtg`, DRM vblank. Risks/study notes: hardcoded SoC topology; `BUG_ON(!of_match_node(...)->data)` is fatal on DT mismatch; unknown subdevice types return `1` not a conventional errno; plane/CRTC pairing depends on manifest order.

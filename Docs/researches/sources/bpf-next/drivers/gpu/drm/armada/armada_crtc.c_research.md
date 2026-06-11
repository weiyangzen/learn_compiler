# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.c`
Main Armada CRTC implementation: mode validation/fixup, timing register calculation including interlaced odd/even-field handling, IRQ/vblank/event delivery, gamma SRAM programming, atomic begin/flush/enable/disable, hardware cursor upload/move, and component bind-time CRTC creation. Important symbols are `armada_drm_crtc_mode_set_nofb()`, `armada_drm_crtc_irq()`, `armada_drm_update_gamma()`, `armada_drm_crtc_cursor_update()`, `armada_crtc_select_clock()`, and `armada_drm_crtc_create()`. Integration spans variant callbacks, overlay/primary plane init, debugfs, and port-based component binding; risks are the intricate interlace timing rewrites, deferred register application on `DUMB_FRAMEDONE`, cursor SRAM format quirks, and manual IRQ/event/vblank sequencing.

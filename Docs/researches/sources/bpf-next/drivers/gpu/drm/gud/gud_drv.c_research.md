# Research: sources/bpf-next/drivers/gpu/drm/gud/gud_drv.c

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gud/gud_drv.c`
- Purpose: main GUD USB DRM driver: USB control transport, descriptor/status handling, mode-config and format setup, buffer allocation, debugfs stats, and probe/disconnect/suspend/resume entry points.
- Important symbols: `gud_usb_control_msg()`, `gud_usb_transfer()`, `gud_usb_get()/set()`, `gud_get_display_descriptor()`, `gud_plane_add_properties()`, `gud_probe()`, and `gud_drm_driver`.
- Dependencies: USB core, DRM atomic/GEM/shmem/fbdev helpers, LZ4, scatter-gather DMA, and GUD protocol structures/constants. It delegates connector creation to `gud_get_connectors()` and plane flushing to `gud_pipe.c`.
- Integration role: owns device lifetime and protocol transport, chooses supported DRM formats from device-advertised pixel formats, allocates bulk/compression buffers, and registers the single-plane/single-CRTC pipeline.
- Risks: protocol robustness depends on optional status polling after control transfers; a misbehaving device can still drive large allocations up to the capped 64 MiB bulk buffer; XRGB8888 emulation depends on fallback conversion support.
- Study notes: read `gud_probe()` as the initialization script; transport helpers intentionally duplicate small buffers off-stack for safe USB control messaging.

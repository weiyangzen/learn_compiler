# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_display.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_display.c`
- Full DRM modeset/display implementation: CRTCs, planes, connectors, client monitor config ingestion, dumb-shadow composition, primary/cursor updates, and framebuffer dirty handling.
- Important symbols: `qxl_modeset_init()/fini()`, `qxl_display_read_client_monitors_config()`, `qxl_crtc_update_monitors_config()`, `qxl_primary_atomic_*`, `qxl_cursor_atomic_*`, `qxl_create_monitors_object()`.
- Dependencies: DRM atomic/KMS helpers, vblank helpers, CRC32, QXL command/image helpers, BO pin/vmap helpers, and the monitor config ABI structures.
- Integration role: translates DRM state into QXL primary-surface changes, cursor commands, and host monitor topology updates.
- Risks/study notes: mode validation is effectively VRAM-size based (`width * height * 4 <= vram_size`), not full bandwidth-aware; dumb-buffer handling relies on a shared shadow surface spanning heads; client monitor config is accepted only if ROM CRC matches, with short retries to avoid torn reads.

# Research: sources/bpf-next/drivers/gpu/drm/tiny/appletbdrm.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/appletbdrm.c`
- Purpose: USB DRM/KMS driver for Apple Touch Bar displays. It negotiates a proprietary bulk-USB protocol, exposes a single fixed mode, and uploads only damaged framebuffer regions.
- Important symbols/config: protocol structs (`appletbdrm_msg_*`, `appletbdrm_frame`, request footer), `struct appletbdrm_device`, and `struct appletbdrm_plane_state` are central; constants enforce 24bpp `BGR888` device semantics despite protocol reporting `RGBA`; plane atomic check precomputes a USB request buffer from damage clips, and update flushes those clips with optional `XRGB8888` conversion.
- Dependencies/integration: uses USB bulk endpoints, DRM shmem/shadow-plane helpers, fixed connector/CRTC/encoder objects, and `drm_dev_register()`; probe sequence is `get_information -> signal_readiness -> setup_mode_config -> register -> clear_display`.
- Risks/study notes: device protocol contains many undocumented fields (`unk_*`), so correctness depends on empirical structure layout; readiness-signal handling is explicitly retry-based; the device’s coordinate system swaps axes and inverts Y, making damage translation a key study point; shutdown clears the display because content persists across boots.

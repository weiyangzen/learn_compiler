# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_plane.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_plane.c`
Purpose: plane implementation for KMB LCD layers, covering format validation, DMA programming, CSC, alpha/blend setup, and plane enable/disable. Key symbols: video/graphics format tables, `check_pixel_format()`, `kmb_plane_atomic_check()`, `get_pixel_format()`, `get_bits_per_pixel()`, `config_csc()`, `kmb_plane_atomic_update()`, and `kmb_plane_init()`. Dependencies: DRM plane helpers, DMA framebuffer helpers, LCD register helpers, and driver-private state from `kmb_drv.h`. Integration role: creates planes, programs per-layer DMA registers and blending, and coordinates EOF/DMA error interrupts with the top-level IRQ handler. Risks/study notes: `KMB_MAX_PLANES` in headers is 2 but the code still describes/configures layer IDs 0-3; primary init loops only `i < KMB_MAX_PLANES`, so GL layers are unreachable here. `addr` is static inside atomic update, which is unusual in atomic code. Format/size become immutable after first configuration due to hardware limits.

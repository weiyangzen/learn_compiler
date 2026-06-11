# Research: sources/bpf-next/drivers/gpu/drm/adp/adp_drv.c

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/adp/adp_drv.c`
Main Apple Display Pipe DRM driver: it sets custom file ops (`adp_open()` refuses processes whose `current->comm` starts with `X`), dumb-buffer sizing, `drm_driver` metadata, plane/CRTC helpers, vblank control, mask-buffer DMA programming in atomic flush, OF resource/IRQ parsing, FE IRQ handling, and component-master binding to the downstream bridge. Dependencies include DRM atomic/KMS/GEM DMA helpers, bridge connector helpers, OF graph, component framework, DMA coherent allocation, and FE/BE MMIO blocks; integration role is the actual KMS device exposing an XRGB8888 primary plane and a DSI bridge chain. Risks are conspicuous: the Xorg workaround is heuristic, `dma_alloc_coherent()` is used without a visible NULL check before `memset()`, `be_irq` is parsed but unused, and flush/event completion still carries a `FIXME` for a proper backend interrupt. Study notes: start with `adp_probe() -> component master -> adp_drm_bind() -> adp_setup_mode_config()`, then inspect `adp_crtc_atomic_flush()` and `adp_fe_irq()` together.

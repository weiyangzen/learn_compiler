# Research: sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm-drv.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm-drv.c`
- Purpose: full Ingenic JZ47xx DRM/KMS driver: DRM device, planes/CRTC, bridge integration, DMA descriptor programming, palette support, pixel clock handling, and optional IPU/component integration.
- Important symbols/config: `struct ingenic_drm`; SoC capability table `struct jz_soc_info`; per-atomic private state `use_palette`; `ingenic_dma_hwdesc`/`ingenic_dma_hwdescs`; custom bridge wrapper `struct ingenic_drm_bridge`.
- Dependencies: regmap MMIO, clocks and rate notifiers, reserved memory, DRM atomic/bridge/GEM DMA helpers, optional IPU component, and bus-format negotiation.
- Integration role: owns the entire LCD controller path, exposes F1 primary and optional F0 overlay planes, configures DMA descriptor chains, applies mode timing, handles vblank, and attaches downstream panels/bridges.
- Risks: complex cross-cutting state: palette use is tracked in a private atomic object; pixel clock changes are synchronized with vblank using a notifier and mutex; `no_vblank` disables vblank if all planes are off; SoC quirks materially alter behavior (`map_noncoherent`, `plane_f0_not_working`, extended descriptors).
- Study note: this file is easiest to understand by splitting it into four concerns: atomic state policy, plane descriptor programming, bridge/bus-format handling, and SoC capability tables.

# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Kconfig

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Kconfig`
- Purpose: Kconfig entry points for the RZ/G2L DU DRM driver and its optional embedded MIPI DSI encoder support.
- Important symbols: `DRM_RZG2L_DU` selects DMA GEM/KMS helper infrastructure and depends on `VIDEO_RENESAS_VSP1`; `DRM_RZG2L_USE_MIPI_DSI` and `DRM_RZG2L_MIPI_DSI` split user-visible enablement from tristate build logic.
- Dependencies/configuration: build requires DRM, OF, and VSP1; MIPI DSI additionally depends on `DRM_BRIDGE` and selects `DRM_MIPI_DSI`.
- Integration role: defines the feature matrix that the `rz-du` sources assume.
- Risks: `def_tristate DRM_RZG2L_DU` couples DSI module state to the main DU driver, so build expectations should follow that linkage.
- Study notes: the Kconfig confirms that VSP1 is not optional for the core DU path here.

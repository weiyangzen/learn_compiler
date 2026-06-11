# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Makefile

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Makefile`
- Purpose: object composition for the RZ/G2L DRM driver and standalone MIPI DSI module.
- Important symbols: `rzg2l-du-drm-y` core objects, conditional `rzg2l_du_vsp.o` inclusion under `CONFIG_VIDEO_RENESAS_VSP1`, and `obj-$(CONFIG_DRM_RZG2L_MIPI_DSI) += rzg2l_mipi_dsi.o`.
- Dependencies/configuration: mirrors the Kconfig split between DU core and MIPI DSI support.
- Integration role: shows that the DU core and the MIPI DSI bridge are separate modules, while VSP support is compiled into the DU module.
- Risks: none in code logic, but the object layout matters when tracing symbol ownership across modules.
- Study notes: useful quick map for which files participate in the main `rzg2l-du-drm` module.

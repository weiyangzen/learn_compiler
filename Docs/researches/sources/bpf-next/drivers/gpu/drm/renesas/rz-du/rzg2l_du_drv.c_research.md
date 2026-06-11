# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.c`
- Purpose: top-level DRM platform driver for RZ/G2L DU, providing SoC match data, probe/remove/shutdown, DMA mask setup, modeset init, and DRM device registration.
- Important symbols: three `rzg2l_du_device_info` instances describe channel masks and output routing; `rzg2l_du_probe()` allocates `struct rzg2l_du_device`, maps MMIO, initializes KMS, and registers the DRM device.
- Dependencies/configuration: uses `devm_drm_dev_alloc`, GEM DMA helpers, fbdev DMA helpers, DT match data, and `rzg2l_du_modeset_init()`.
- Integration role: root object owner for the RZ/G2L DU subsystem and source of per-SoC routing policy.
- Risks: output routing is static and minimal; failures after KMS init rely on `drm_kms_helper_poll_fini()` cleanup without more granular rollback in this file.
- Study notes: the SoC tables are the best place to see which outputs each supported variant exposes.

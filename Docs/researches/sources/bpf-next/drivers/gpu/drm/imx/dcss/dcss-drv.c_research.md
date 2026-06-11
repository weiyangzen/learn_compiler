# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-drv.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-drv.c`
- Purpose: platform-driver entry point that creates the DCSS core device and attaches the KMS layer.
- Important symbols: `struct dcss_drv`, `dcss_drv_dev_to_dcss()`, `dcss_drv_dev_to_drm()`, `dcss_drv_platform_probe/remove/shutdown()`, `dcss_types[]`, `dcss_of_match`.
- Dependencies: OF graph for remote endpoint detection, DCSS device core, DCSS KMS attach/detach helpers, DRM module-platform-driver macro.
- Integration role: top-level glue between the platform device, DCSS hardware core, and DRM/KMS frontend.
- Risks: HDMI-vs-DSI output mode is inferred solely from the remote endpoint compatible string; destroy path assumes KMS attach completed if probe passed that point.
- Study notes: only `DCSS_IMX8MQ` type data is defined here, with fixed submodule offsets baked into the match data.

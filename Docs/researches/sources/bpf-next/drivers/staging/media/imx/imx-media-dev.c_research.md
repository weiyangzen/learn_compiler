# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-dev.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-dev.c`
- Purpose: top-level i.MX5/6 media controller platform driver that creates `imx_media_dev`, discovers OF-described CSI subdevices, registers async notifiers, and adds the mem2mem CSC/scaler node after graph completion.
- Key symbols: `imx_media_subdev_bound()` registers IPU-internal synchronous subdevices when a CSI subdevice binds; `imx6_media_probe_complete()` chains into the common completion path then creates/registers `m2m_vdev`.
- Dependencies/integration: uses `imx_media_dev_init()`, `imx_media_add_of_subdevs()`, `imx_media_dev_notifier_register()`, `imx_media_register_ipu_internal_subdevs()`, and CSC/scaler init/register helpers. Removal unwinds notifier, internal subdevices, media device, and optional mem2mem node.
- Configuration role: matches DT compatible `"fsl,imx-capture-subsystem"` and names the platform driver `imx-media`.
- Risks/study notes: the mem2mem scaler is only instantiated after async graph completion, so initialization order matters. Cleanup does not explicitly call a scaler “remove” helper, relying on unregister/release paths.

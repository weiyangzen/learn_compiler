# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.c`

- Purpose: top-level platform driver for i.MX8-family ISI, handling device discovery, platform variants, media/V4L2 registration, async source binding, and PM.
- Important symbols: `struct mxc_isi_async_subdev` extends notifier connections with a port number; `mxc_isi_v4l2_init()` registers the crossbar, pipelines, optional mem2mem device, and async notifier; the `mxc_imx*_*data` tables encode SoC topology and hardware quirks.
- Dependencies: media-controller/V4L2 core, firmware graph endpoints, device links, PM runtime/system sleep, syscon regmap for gaskets, clock bulk APIs, and helper modules declared in `imx8-isi-core.h`.
- Integration role: this file is the composition root for the ISI subsystem; it creates the crossbar and per-channel pipelines, connects external sources to crossbar sink pads, and exposes the media device once async binding completes.
- Risks: `dma_set_mask_and_coherent()` has its return value ignored; error handling in `mxc_isi_v4l2_init()` is asymmetric, with partial registrations relying on broader cleanup rather than explicitly unregistering already-registered pipes/video nodes; ownership/lifetime of `isi->pipes` depends on `kzalloc_objs()` semantics, which are not visible here.
- Study notes: platform data captures key ABI differences such as number of ports/channels, register spacing, interrupt-bit layout, gasket flavor, buffer-order quirk (`buf_active_reverse`), and 32-bit vs 36-bit DMA support; PM resume deliberately resumes all pipelines and mem2mem independently, keeping the last failure code instead of aborting early.

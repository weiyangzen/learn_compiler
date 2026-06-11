# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.c`
- Purpose: implements the CSI-2 receiver subdevice, context programming, IRQ handling, media links, format negotiation, and memory/video-port streaming control for CSI2A (and partly CSI2C initialization).
- Important symbols/config: `csi2_recv_config()`, `csi2_ctx_map_format()`, `csi2_ctx_config()`, `csi2_timing_config()`, `csi2_configure()`, `csi2_set_stream()`, `csi2_link_setup()`, `omap3isp_csi2_reset()`. `__csi2_fmt_map` is the key visible format-routing table indexed by pixel family, destination, decompression mode, and 3630-vs-older revision.
- Dependencies: uses V4L2/media helpers, `ispreg.h` register fields, `omap3isp_csiphy_acquire/release`, `omap3isp_sbl_enable/disable`, `omap3isp_video_*`, format metadata via `omap3isp_video_format_info()`, and generic pipeline sync helpers.
- Integration role: CSI2 sits between an external sensor/PHY and two possible outputs: memory capture and/or CCDC video-port forwarding. Context 0 is the only configured context in the visible code, even though hardware/header expose up to 8 contexts.
- Risks: `csi2_configure()` returns `-EBUSY` when already enabled, but `csi2_set_stream()` ignores that return value and continues; `omap3isp_csi2_init()` initializes `csi2c` fields for revision 15.0 but visible cleanup/register_entities only handle `csi2a`; output multiplexing policy is partly enforced by link-setup hacks rather than a clearer graph model.
- Study notes: early frame skipping is implemented by temporarily routing to memory-only/no-VP until the skip counter expires, then reprogramming the mapped format and re-enabling the context. Memory-output underrun is handled by deferring hardware restart until a new buffer is queued.

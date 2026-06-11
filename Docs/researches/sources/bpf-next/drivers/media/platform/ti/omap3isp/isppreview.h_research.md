# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.h`
- Purpose: preview module header defining feature bits, pad/link enums, parameter storage structs, and the main `isp_prev_device`.
- Important symbols/config: brightness/contrast control ranges, `OMAP3ISP_PREV_CONTRAST`, `OMAP3ISP_PREV_BRIGHTNESS`, `OMAP3ISP_PREV_FEATURES_END`, `enum preview_input_entity`, `PREVIEW_OUTPUT_*`, `enum preview_ycpos_mode`, `struct prev_params`, `struct isp_prev_device`.
- Dependencies: includes `linux/omap3isp.h`, `media/v4l2-ctrls.h`, and `ispvideo.h`.
- Integration role: captures both media-graph-facing state (subdev/pads/formats/crop/video nodes) and preview-specific dynamic state (dual parameter banks, CFA order, lock, stream state).
- Risks: feature-bit namespace extends beyond public UAPI-defined bits; callers must treat the bitmask carefully. Comment mentions `params.shadow` and `underrun`, but the actual structure uses two `params[]` slots and `dmaqueue_flags`; comments lag implementation slightly.
- Study notes: `params.active` is a bitmask selecting which feature currently lives in `params[0]`; it is not a simple “active bank number”, which is easy to miss when reading the switching logic.

# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.h`
- Purpose: minimal histogram module header.
- Important symbols/config: `ISPHIST_IN_BIT_WIDTH_CCDC` and `omap3isp_hist_init()/cleanup()` prototypes.
- Dependencies: includes `linux/omap3isp.h`; forward-declares `struct isp_device`.
- Integration role: exposes histogram module lifecycle to the rest of the ISP driver while leaving all detailed config structures to public UAPI headers.
- Risks: none visible beyond being intentionally thin.
- Study notes: `ISPHIST_IN_BIT_WIDTH_CCDC` is used by histogram-bin/shift calculations in `isphist.c`.

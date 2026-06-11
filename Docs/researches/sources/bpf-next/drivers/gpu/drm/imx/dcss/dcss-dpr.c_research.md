# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dpr.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dpr.c`
- Purpose: Display Pixel Reader programming for framebuffer format, addressing, tiling, rotation, and runtime enable state across three channels.
- Important symbols: many DPR register fields, `struct dcss_dpr_ch`, `dcss_dpr_set_res()`, `dcss_dpr_addr_set()`, `dcss_dpr_format_set()`, `dcss_dpr_enable()`, `dcss_dpr_write_sysctrl()`, `dcss_dpr_set_rotation()`.
- Dependencies: DCSS context loader, DRM format info/modifiers, raw MMIO for initial channel setup.
- Integration role: translates framebuffer metadata into DPR hardware/context-loader writes used for scanout by the DCSS pipeline.
- Risks: channel capabilities differ, but tile handling is partly hardcoded by channel number; some format mappings are table-driven but incomplete; sysctrl writes are deferred until `dcss_dpr_write_sysctrl()` under CTXLD lock.
- Study notes: resolution is padded to hardware tile/buffer granularity by `*_adjust()` helpers, not programmed exactly as source width/height.

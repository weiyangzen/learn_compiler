# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/disp.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/disp.c`
- Purpose: r570 display RM backend for channel allocation, pushbuffer binding, DP capability/control, backlight, and connector/head queries.
- Important symbols: `r570_dmac_alloc`, `r570_disp_chan_set_pushbuf`, `r570_dp_set_indexed_link_rates`, `r570_dp_get_caps`, `r570_bl_ctrl`, `r570_disp_get_active`, `r570_disp_get_connect_state`, `r570_disp_get_supported`, `r570_disp_get_static_info`, table `r570_disp`.
- Dependencies: RM control/alloc helpers, display ABI from `nvrm/disp.h`, `nvhw/drf.h`, internal RM subdevice handles from `gsp->internal`.
- Integration role: concrete display API for r570, bridging nvkm display objects and RM/GSP control RPCs.
- Risks: several control structs appear to rely on fields/macros not visible in the r535 `disp.h` excerpt, which highlights cross-generation ABI/header drift risk; display IDs are treated as bit positions (`BIT(outp->index)` / `BIT(display_id)`), so wrong index interpretation would be user-visible.
- Study notes: split between object allocation (`dmac_alloc`), pushbuffer memory attachment (`set_pushbuf`), and pure control queries. Internal-subdevice controls are used for privileged/static operations.

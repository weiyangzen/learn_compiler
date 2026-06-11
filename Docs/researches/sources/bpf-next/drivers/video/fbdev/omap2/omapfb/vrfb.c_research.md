# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/vrfb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/vrfb.c`
- Purpose: low-level driver and exported helper library for the OMAP VRFB rotation engine.
- Important symbols/configuration: register macros `SMS_ROT_*`; global context bookkeeping via `ctx_map`, `ctxs`, `num_ctxs`, `vrfb_base`; exported APIs `omap_vrfb_request_ctx`, `omap_vrfb_release_ctx`, `omap_vrfb_setup`, `omap_vrfb_map_angle`, `omap_vrfb_min_phys_size`, `omap_vrfb_max_height`, `omap_vrfb_adjust_size`, `omap_vrfb_supported`, `omap_vrfb_restore_context`.
- Dependencies: platform resources, `request_mem_region`/`release_mem_region`, ioremap APIs, and the public `struct vrfb` definition from `<video/omapvrfb.h>`.
- Integration role: supplies the rotation context allocation and address-space translation used by OMAP fbdev when `rotation_type == OMAP_DSS_ROT_VRFB`.
- Risks: only 2-byte and 4-byte pixel sizes are accepted in `omap_vrfb_setup()` and other cases `BUG()`; context availability is global and limited; `omap_vrfb_request_ctx()` reserves four virtual views per context, so failures can be resource-fragmentation sensitive.
- Study notes: YUV modes are treated specially by doubling `bytespp` and halving width before programming; the “extra physical size” helpers explain why VRFB buffers need more backing memory than plain linear framebuffers.

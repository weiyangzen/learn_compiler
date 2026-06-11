# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.c`
- Purpose: implements the OMAP3 preview engine subdevice, including parameter-table management, feature enable/config sequencing, crop/format negotiation, video-node integration, streaming state machine, and ISR-side parameter switching.
- Important symbols/config: `preview_config_*` helpers for every processing block, `preview_params_lock/unlock/switch()`, `preview_config()`, `preview_setup_hw()`, `preview_configure()`, `preview_set_stream()`, `preview_isr_buffer()`, V4L2 control handlers for brightness/contrast, and media link setup. Static tables `cfa_coef_table`, `gamma_table`, `noise_filter_table`, `luma_enhance_table` are compiled in from separate headers.
- Dependencies: uses `ispreg.h`, V4L2 controls/subdev/media APIs, `omap3isp_video_*`, SBL/subclock helpers, format metadata (`omap3isp_video_format_info()`), pipeline sync helpers, and userspace config structs from `linux/omap3isp.h`.
- Integration role: preview is the main programmable image-processing stage between raw/grayscale input and YUV output to memory or the resizer. It supports both on-the-fly CCDC input and memory-backed single-shot processing.
- Risks: parameter management is complex and lock-sensitive; it uses dual active/shadow parameter sets with per-feature busy/update bitmaps, so concurrency bugs would be subtle. `preview_link_setup()` uses the same remote-subdev index hack as other blocks. Output scaling through averager exists in hardware but is hardcoded unsupported, so source size is forced to crop size. Hardware alignment quirks are worked around in several places (64-byte input buffer alignment, crop margins, offset alignment).
- Study notes: the most important architectural idea is deferred/shadowed feature programming. Userspace updates land in the inactive parameter set, ISR swaps sets when safe, and `preview_setup_hw()` only touches the newly active subset. Crop logic intentionally assumes worst-case internal filter margins so features can toggle during streaming without renegotiating formats.

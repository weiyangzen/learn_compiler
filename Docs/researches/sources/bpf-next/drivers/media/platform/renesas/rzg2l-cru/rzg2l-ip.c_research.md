# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-ip.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-ip.c`
- Purpose: internal CRU image-processing subdevice, modeling the CRU’s sink/source pad format space and coordinating upstream pre/post-stream callbacks with CRU DMA start/stop.
- Important symbols: `rzg2l_cru_ip_formats[]` maps incoming CSI-2 media-bus codes to output V4L2 formats, CSI-2 datatypes, and YUV/raw classification; helpers `*_code_to_fmt`, `*_format_to_fmt`, `*_index_to_fmt` support both negotiation and capture-node format enumeration.
- Dependencies/integration: sits between CSI-2 and the CRU video node; registered dynamically from `rzg2l-core.c`; calls `rzg2l_cru_start_image_processing()`/`stop_image_processing()` from `rzg2l-video.c`.
- Risks: `rzg2l_cru_ip_get_src_fmt()` returns a `v4l2_mbus_framefmt *` after unlocking the subdev state, which looks lifetime-unsafe; stream-on order deliberately uses remote `pre_streamon`, then CRU start, then remote `s_stream`, so regressions here can deadlock startup.
- Study notes: this file is mostly format policy and stream sequencing glue, not buffer management.

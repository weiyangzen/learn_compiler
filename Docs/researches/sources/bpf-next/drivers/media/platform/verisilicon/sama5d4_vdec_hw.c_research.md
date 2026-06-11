# Research: sources/bpf-next/drivers/media/platform/verisilicon/sama5d4_vdec_hw.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/sama5d4_vdec_hw.c`
Purpose: minimal variant description for the SAMA5D4 Hantro VDEC block.

Important symbols/configuration: `sama5d4_vdec_fmts` exposes NV12 plus stateless MPEG-2/VP8/H.264 decode at HD-limited dimensions; `sama5d4_vdec_postproc_fmts` exposes YUYV postprocessed output. `sama5d4_vdec_codec_ops` maps all three codecs to generic G1 decode/init/exit/reset routines. `sama5d4_vdec_variant` packages formats, postproc ops, IRQ list, clock names, and codec mask.

Dependencies/integration: pure integration file; depends on generic Hantro G1 helpers and is consumed by platform matching code elsewhere.

Risks/study notes: no custom reset/init/IRQ logic beyond generic G1. The file is small but defines the entire advertised hardware capability surface for this platform.

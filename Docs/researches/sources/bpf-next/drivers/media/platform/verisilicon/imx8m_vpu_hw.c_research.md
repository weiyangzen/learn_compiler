# Research: sources/bpf-next/drivers/media/platform/verisilicon/imx8m_vpu_hw.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/imx8m_vpu_hw.c`
- Purpose: i.MX8M platform/variant description for Hantro-based VPUs, including reset/clock sequencing, supported formats, codec op tables, IRQ/clock/reg resources, and exported `hantro_variant` objects.
- Important symbols: register offsets `CTRL_*`, reset/clock bits, `imx8mq_runtime_resume()`, format tables `imx8m_vpu_*_fmts`, codec op tables `imx8mq_vpu_*_codec_ops`, variants `imx8mq_vpu_variant`, `imx8mq_vpu_g1_variant`, `imx8mq_vpu_g2_variant`, `imx8mm_vpu_g1_variant`.
- Configuration/state: G1 exposes MPEG2/VP8/H264 decode and optional YUYV postproc; G2 exposes HEVC/VP9 decode with 8/10-bit raw and postprocessed formats. Format entries encode frame-size constraints, step sizes, `max_depth`, `match_depth`, and `postprocessed`.
- Dependencies: clock framework, MMIO access, Hantro codec run/reset/init/exit functions, device tree match tables.
- Integration role: this file is the hardware capability registry consumed by common code such as `hantro_v4l2.c`. Variant tables are the bridge from generic logic to SoC-specific resources and codecs.
- Risks: `imx8mq_runtime_resume()` programs fuse registers after enabling clocks, then immediately disables clocks, so other power-management paths must tolerate that sequence; variant format tables must stay consistent with codec ops and bit-depth matching rules; combined/shared-resource and split G1/G2 variants have subtly different reset behavior.
- Study notes: the most useful path is variant table -> format table -> codec op table -> common V4L2 dispatch.

# Research: sources/bpf-next/drivers/media/platform/verisilicon/sunxi_vpu_hw.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/sunxi_vpu_hw.c`
Purpose: Allwinner sunxi Hantro G2 integration for VP9 decode plus postprocessing.

Important symbols/configuration: format tables expose tiled NV12/P010 decode outputs (`*_4L4`) and linear NV12/P010 postprocessed outputs, all with 32-pixel granularity and UHD limits. `sunxi_vpu_hw_init()` forces the module clock to 300 MHz. `sunxi_vpu_reset()` uses reset-controller reset. `sunxi_vpu_codec_ops` binds `HANTRO_MODE_VP9_DEC` to G2 VP9 run/done/init/exit hooks. The final variant enables `double_buffer`, `legacy_regs`, and `late_postproc`.

Dependencies/integration: depends on Hantro G2 VP9 core and platform reset/clock infrastructure.

Risks/study notes: the extra variant flags are the key integration detail; they alter core behavior beyond simple codec selection. No other codecs are exposed here.

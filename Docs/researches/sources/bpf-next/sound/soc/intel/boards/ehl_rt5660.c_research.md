# Research: sources/bpf-next/sound/soc/intel/boards/ehl_rt5660.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/ehl_rt5660.c`
- Purpose: Elkhart Lake machine driver for RT5660 plus DMIC and optional iDisp HDMI backends.
- Important symbols/config: `struct sof_card_private` here only tracks HDMI PCM list and `idisp_codec`; `rt5660_hw_params()` programs codec sysclk from PLL1 and PLL source from BCLK (`rate * 50 -> rate * 512`); `hdmi_link_init()` downgrades HDMI codec links to dummy codecs when `codec_mask` lacks `IDISP_CODEC_MASK`.
- Dependencies/integration: Depends on `hda_dsp_common.c` for HDMI mixer/control creation and on static DAI link definitions for SSP0, DMIC01/16k, and four HDMI outputs. `card_late_probe()` only builds HDMI controls if the first HDMI runtime was captured and iDisp is present.
- Risks/study notes: `HDMI_LINK_START`/`HDMI_LINE_END` index math assumes stable layout of `ehl_rt5660_dailink[]`. HDMI control build uses the first tracked HDMI codec DAI component only. This is a small board-specific file compared to later generic SOF board-helper flow.

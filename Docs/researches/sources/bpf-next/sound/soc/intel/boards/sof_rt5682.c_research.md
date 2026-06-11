# Research: sources/bpf-next/sound/soc/intel/boards/sof_rt5682.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_rt5682.c`
- Purpose: SOF machine driver for RT5682/RT5682S/RT5650 headset codecs with a broad set of optional speaker amps and platform quirks.
- Important symbols/config: `sof_rt5682_quirk` controls MCLK enable and SSP placement; DMI table overrides quirks for many boards; `sof_rt5682_codec_init()` configures ASRC for 24 MHz MCLK, optionally rate-programs legacy-platform MCLK, and installs headset jack callbacks; `sof_rt5682_hw_params()` selects PLL source from MCLK or BCLK, handles RT5650/RT5682/RT5682S differences, programs sysclk and 2-slot TDM width; `sof_card_dai_links_create()` chooses codec component array and amp helper.
- Dependencies/integration: Deeply tied to `sof_board_helpers`, `sof_maxim_common`, `sof_realtek_common`, and `sof_ti_common`, plus codec-specific ASRC helpers from RT5645/RT5682/RT5682S.
- Risks/study notes: This is one of the most quirk-heavy drivers; behavior changes across legacy BYT/CHT, GLK, CML, and newer platforms. Card name is rewritten for RT5650 and for compatibility SKUs. Legacy MCLK handling explicitly works around firmware-owned clock state and can fail mid-probe.

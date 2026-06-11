# Research: sources/bpf-next/sound/soc/intel/boards/sof_nau8825.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_nau8825.c`
- Purpose: SOF machine driver for NAU8825 headset codec with selectable amp backends including Maxim, Nuvoton, and Realtek helpers.
- Important symbols/config: `sof_nau8825_codec_init()/exit()` manage jack wiring and button mappings; `sof_nau8825_hw_params()` sets sysclk source to FLL block and configures PLL from BCLK to `rate * 256`; `sof_card_dai_links_create()` applies codec-specific link data then switches amp link among MAX98360A, MAX98373, NAU8318, RT1015P, or RT1019P.
- Dependencies/integration: Built on `sof_board_helpers`, `sof_maxim_common`, `sof_nuvoton_common`, and `sof_realtek_common`. `board_ids[]` encode SSP codec/amp placement, HDMI count, and BT-offload presence.
- Risks/study notes: Like other helper-based drivers, all success depends on `ctx->codec_link` and optional `ctx->amp_link` being produced by helper logic. Late probe disables MAX98373 pins after boot to avoid them being left enabled.

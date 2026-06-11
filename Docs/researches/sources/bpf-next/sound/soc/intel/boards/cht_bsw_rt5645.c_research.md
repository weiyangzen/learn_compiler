# Research: sources/bpf-next/sound/soc/intel/boards/cht_bsw_rt5645.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/cht_bsw_rt5645.c`
- **Purpose:** Cherrytrail/Braswell machine driver for several RT5645-family HIDs, also supporting RT5650, with routing variations for codec type, SSP0/SSP2 transport, AIF1/AIF2 selection, and a Chromebook clock quirk.
- **Important symbols/config:** `snd_soc_cards[]` maps ACPI HIDs to `CODEC_TYPE_RT5645/RT5650` and the correct base `snd_soc_card`; `cht_rt5645_quirk` selects SSP/AIF routing and `PMC_PLT_CLK_0`; `cht_codec_init()` chooses ASRC source, adds the appropriate transport routes, creates jack detection, and programs MCLK; `cht_codec_fixup()` bifurcates between SSP0 I2S 16-bit and SSP2 TDM 24-bit modes.
- **Dependencies:** ACPI runtime HID lookup, DMI quirk handling, clock framework, Intel SoC quirk helpers, RT5645 codec helpers and metadata export.
- **Integration role:** This file is a multi-codec umbrella for Cherrytrail/Braswell Realtek variants, picking one of two card templates and then mutating dai-link codec name/DAI/CPU port based on firmware and CHAN data.
- **Risks:** Probe mutates shared static dai-link state and two static card objects. The quirk table is small, so many boards depend entirely on default CHAN/transport assumptions. Different codec types share much of the same plumbing, so regressions can cross-affect RT5645 and RT5650 paths.
- **Study notes:** The key distinction is transport mode: SSP0 uses I2S/16-bit, SSP2 uses DSP_B/TDM/24-bit. The file also shows a pattern of selecting different DAPM route tables based on codec type while reusing the same dai-link array.

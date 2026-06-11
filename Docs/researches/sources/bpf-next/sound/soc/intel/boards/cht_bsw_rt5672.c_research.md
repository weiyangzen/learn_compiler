# Research: sources/bpf-next/sound/soc/intel/boards/cht_bsw_rt5672.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/cht_bsw_rt5672.c`
- Purpose: Cherry Trail/Braswell ASoC machine driver for RT5672/RT5670 codec boards; defines FE/BE DAI links, DAPM graph, jack handling, suspend/resume hooks, and probe-time ACPI/clock fixups.
- Important symbols/config: `struct cht_mc_private` stores jack, codec ACPI name, `mclk`, and SSP0/SSP2 selection; `platform_clock_control()` switches codec PLL/sysclk between platform MCLK and internal RCCLK; `cht_codec_fixup()` forces 48 kHz stereo and chooses 16-bit SSP0 vs 24-bit SSP2; probe rewrites codec name from ACPI HID and optionally swaps CPU DAI to `ssp0-port`.
- Dependencies/integration: Uses RT5670 codec helpers (`rt5670_sel_asrc_clk_src`, jack suspend/resume, jack detect), Intel quirk helpers (`soc_intel_is_byt`, `snd_soc_acpi_sof_parent`), ACPI GPIO mapping, and `pmc_plt_clk_3` MCLK. Card naming diverges for SOF vs non-SOF parent.
- Risks/study notes: Global `snd_soc_card_cht` and `cht_dailink[]` are mutated during probe, so correctness relies on effectively single-board instantiation. Clock sequencing is delicate: MCLK is enabled/disabled around PLL/sysclk setup and around rate changes. The file also hardcodes `RT5672_I2C_DEFAULT` then patches it dynamically, so codec enumeration path matters.

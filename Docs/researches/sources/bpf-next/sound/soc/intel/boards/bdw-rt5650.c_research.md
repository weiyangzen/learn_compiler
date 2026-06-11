# Research: sources/bpf-next/sound/soc/intel/boards/bdw-rt5650.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bdw-rt5650.c`
- **Purpose:** Broadwell machine driver wiring an RT5650/RT5645-family codec to the Intel DSP path, with DPCM front-end/back-end links and headset/speaker/DMIC topology.
- **Important symbols/config:** `bdw_rt5650_priv` stores codec component and optional HP GPIO pointer; `broadwell_ssp0_fixup()` hard-fixes BE params to 48 kHz, 2-4 channels, 24-bit; `bdw_rt5650_hw_params()` programs codec PLL/sysclk; `bdw_rt5650_init()` enables ASRC, sets 4-slot TDM, and registers jack detection.
- **Dependencies:** Uses ASoC core APIs, ACPI machine data (`snd_soc_acpi_mach`), and RT5645 codec helpers/constants from `../../codecs/rt5645.h`.
- **Integration role:** Exposes one FE (`System PCM`) and one BE (`ssp0-port` to `i2c-10EC5650:00`), then switches card/driver naming depending on whether the parent is legacy SST/CATPT or SOF.
- **Risks:** Static global jack structs (`headphone_jack`, `mic_jack`) assume singleton-style usage. Probe dereferences `pdev->dev.platform_data` without visible local validation. `gpio_hp_en` exists in private data but is unused in this file.
- **Study notes:** The card is `fully_routed`; most board behavior is encoded in DAPM routes plus BE fixup. The “pretend MCLK is 24.576 MHz” comment is important: sysclk programming deliberately diverges from physical clock to satisfy codec clock-selection logic.

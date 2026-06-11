# Research: sources/bpf-next/sound/soc/intel/boards/bdw-rt5677.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bdw-rt5677.c`
- **Purpose:** Broadwell machine driver for RT5677, including wake-on-voice DSP path, ACPI GPIO-based jack detection, and explicit headphone-amp GPIO control.
- **Important symbols/config:** `bdw_rt5677_event_hp()` delays HP enable by 70 ms and toggles `gpio_hp_en`; ACPI GPIO indices/mappings define plug/mic/amp lines; `bdw_rt5677_dsp_hw_params()` separately configures the codec DSP/WoV link PLL; suspend/resume force-disable and re-enable `MICBIAS1`.
- **Dependencies:** ASoC, ACPI GPIO mapping APIs, RT5677 codec helpers, and a SPI-backed DSP-buffer DAI (`spi-RT5677AA:00`).
- **Integration role:** Has three links: FE `System PCM`, a non-DPCM capture-only “Wake on Voice” link to codec DSP buffer, and the BE codec link over `ssp0-port`.
- **Risks:** Uses global static jack/GPIO descriptors again. `.exit()` must defensively release `gpio_hp_en` because `.init()` is not guaranteed to run first; that indicates lifecycle edge cases. GPIO add failures are logged but not fatal, so jack functionality can silently degrade.
- **Study notes:** This file is a good example of a machine driver doing more than routing: it also manages external analog power sequencing and an auxiliary DSP capture path.

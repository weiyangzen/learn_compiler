# Research: sources/bpf-next/sound/soc/intel/boards/cht_bsw_max98090_ti.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/cht_bsw_max98090_ti.c`
- **Purpose:** Cherrytrail/Braswell machine driver for MAX98090 with optional TI `ts3a227e` jack-detect companion, plus clock quirks for Chromebook-family boards.
- **Important symbols/config:** `QUIRK_PMC_PLT_CLK_0` switches clock source behavior; `cht_ti_jack_event()` toggles `SHDN` and `MICBIAS` pins when microphone presence changes; `cht_codec_init()` either relies on the TI auxiliary device or falls back to GPIO-based jack detect; `cht_max98090_headset_dev` registers `ts3a227e` as an aux device.
- **Dependencies:** DMI, ACPI GPIO mappings, common clock framework, MAX98090 codec API, TS3A227E codec/aux helper, Atom SST controls.
- **Integration role:** Combines a standard Atom FE/BE layout with optional aux-device-based headset detection. Probe also adapts to boards where the MAX98090 MCLK is wired to `pmc_plt_clk_0` and must remain continuously enabled.
- **Risks:** The clock quirk is critical: comments state some boards fail permanently if the driver toggles the clock. Behavior diverges significantly depending on whether `104C227E` is present in ACPI.
- **Study notes:** This file is a good example of an ASoC card using `aux_dev` to stitch in a second chip that participates in jack detection.

# Research: sources/bpf-next/sound/soc/intel/boards/bytcr_rt5640.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcr_rt5640.c`
- **Purpose:** Large Baytrail CR RT5640/RT5645-family machine driver covering many OEM variants through DMI quirks, ACPI `CHAN` routing hints, optional MCLK, alternate AIF/SSP wiring, dual-headset special cases, and software-node codec properties.
- **Important symbols/config:** `byt_rt5640_quirk` is the central bitfield for input map, jack-detect source, over-current settings, mono speaker, diff mic, SSP/AIF routing, MCLK source/rate, lineout/headset2 behavior, and special AMCR0F28 / ElitePad handling. `byt_rt5640_add_codec_device_props()` injects Realtek properties before codec probe. `byt_rt5640_init()` assembles DAPM routes and jack behavior based on the quirk set.
- **Dependencies:** DMI, ACPI package parsing (`CHAN`), clock framework, GPIO/property APIs, Intel SoC quirk helpers, Realtek RT5640 codec helper APIs, possible fallback I2C client discovery for broken Android firmware.
- **Integration role:** This is a compatibility umbrella driver: it rewires the same static card template to match many Baytrail CR devices and exports components/long-name metadata describing the chosen configuration.
- **Risks:** Very high configuration complexity. Static globals, mutable dai-link names, and many quirk combinations create regression risk. Fallback device lookup for broken DSDTs and AMCR0F28 special handling show dependence on nonstandard firmware. Invalid quirk combos are logged but not always prevented from proceeding.
- **Study notes:** The most important study path is: probe-time quirk selection -> software-node/property injection -> runtime DAPM route selection -> jack-detect setup. This file demonstrates how Linux ASoC machine drivers absorb firmware and board inconsistencies.

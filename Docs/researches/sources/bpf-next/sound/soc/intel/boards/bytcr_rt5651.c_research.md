# Research: sources/bpf-next/sound/soc/intel/boards/bytcr_rt5651.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcr_rt5651.c`
- **Purpose:** RT5651-based Baytrail CR machine driver, structurally similar to `bytcr_rt5640.c` but with a simpler quirk matrix and explicit external-amp / HP-detect GPIO support.
- **Important symbols/config:** `byt_rt5651_quirk` controls input map, jack-detect source, DMIC enable, MCLK source/rate, SSP/AIF routing, swapped headphone channels, mono speaker, and inverted JD. `byt_rt5651_add_codec_device_props()` pushes codec properties via software node. `byt_rt5651_init()` adds route variants, card controls, programs MCLK, and creates the jack either with button support or external HP-detect GPIO only.
- **Dependencies:** ACPI device lookup and package parsing, clock framework, GPIO/property APIs, DMI quirks, RT5651 codec definitions, Intel SoC quirk helpers.
- **Integration role:** Same Atom DPCM FE model as other Baytrail drivers, but probe customizes codec name, SSP port, codec DAI (`aif1` vs `aif2`), GPIO mappings, and metadata strings before registration.
- **Risks:** Shared static state is mutated during probe; multiple probe instances would not be isolated. Quirk and GPIO behavior can drift apart if DMI callbacks forget to set `byt_rt5651_gpios`. Long-name/components metadata depends on quirk correctness and may misdescribe the board if the quirk is wrong.
- **Study notes:** Compared with RT5640, this driver is easier to reason about because more board variation is collapsed into a smaller set of maps and property flags.

# Research: sources/bpf-next/sound/soc/img/pistachio-internal-dac.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/pistachio-internal-dac.c`
- Purpose: codec-style driver for the Pistachio SoC internal DAC, handling regulator-powered bring-up, syscon-backed register access, runtime PM, DAPM widgets/routes, and a simple playback switch.
- Important symbols: `struct pistachio_internal_dac` contains `regmap` and `VDD` regulator; `pistachio_internal_dac_reg_writel()` writes indirect GTI address/data/WE sequences; `pistachio_internal_dac_pwr_on/off()` sequence reset, power bit, and powerdown control; component driver exposes one playback DAI and DAPM endpoints `AOUTL`/`AOUTR`.
- Dependencies: needs syscon phandle `img,cr-top`, regulator `VDD`, runtime PM, and ASoC codec/component registration. Supported formats are `S24_LE` and `S32_LE`.
- Integration role: on-SoC sink codec component intended to pair with an SoC CPU DAI/machine driver rather than provide DMA/transport itself.
- Risks: probe requires specific regulator voltages of 1.8 V or 3.3 V and fails otherwise. Power sequencing is manual and hardware-specific; mistakes in GTI indirect writes would be hard to debug.
- Study notes: unlike the other IMG files, this is a codec component with DAPM and mixer controls, not a CPU DAI transport block. Its indirect register write helper is the most hardware-specific part.

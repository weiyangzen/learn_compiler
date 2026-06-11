# Research: sources/bpf-next/sound/soc/tegra/tegra30_i2s.h

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra30_i2s.h`
- Purpose: Register map, bitfield definitions, and driver-private structs for Tegra30 I2S.
- Important symbols: register offsets `TEGRA30_I2S_CTRL` through `TEGRA30_I2S_LCOEF_2_4_2`; control-field macros for transfer enable, master/slave mode, frame format, LRCK polarity, bit size, timing, offsets, TDM slot masks, flow counters, and filter coefficients.
- Key structs: `tegra30_i2s_soc_data` abstracts SoC-specific CIF programming; `tegra30_i2s` stores clock, AHUB CIF IDs, DMA channel names/data, regmap, and PCM config.
- Dependencies: `tegra_pcm.h`, AHUB enums/types referenced from `tegra30_ahub.h`, DMAengine DAI DMA data.
- Integration role: Shared contract between `tegra30_i2s.c` and Tegra AHUB/PCM helpers; especially important for ABI-like register programming.
- Risks: field names encode hardware semantics directly, so misuse is easy; `cif_id` exists in `struct tegra30_i2s` but is not used in the visible driver.
- Study notes: `*_MASK_US` macros expose raw unshifted hardware widths; slot controls are only 8 bits wide for RX/TX masks.

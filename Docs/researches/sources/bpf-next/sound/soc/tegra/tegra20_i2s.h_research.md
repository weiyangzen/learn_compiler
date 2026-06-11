# Research: sources/bpf-next/sound/soc/tegra/tegra20_i2s.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_i2s.h`
- Purpose: Register map, bit encodings, and private state struct for the Tegra20 I2S block.
- Key symbols/config: Defines control/status/timing/FIFO offsets, bit-format and bit-size encodings, FIFO attention-level constants, and `struct tegra20_i2s` containing the mutable DAI instance, clock, DMA data, regmap, and reset control.
- Integration/risks/study notes: The header exposes broader hardware capability than the current DAI caps use; useful when checking whether the narrow userspace format advertisement is intentional or stale.

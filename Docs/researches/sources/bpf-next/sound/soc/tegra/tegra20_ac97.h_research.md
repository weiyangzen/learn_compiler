# Research: sources/bpf-next/sound/soc/tegra/tegra20_ac97.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_ac97.h`
- Purpose: Hardware definitions and driver-private struct for the Tegra20 AC’97 controller.
- Key symbols/config: Enumerates controller/CMD/status/FIFO offsets, bit masks for reset/busy/status/interrupt behavior, and `struct tegra20_ac97` with clock, reset, regmap, GPIOs, and DMA descriptors.
- Integration/risks/study notes: Serves both register encoding and runtime state layout; any extension to multi-codec or richer FIFO handling would likely start by changing this struct.

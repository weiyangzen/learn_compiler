# Research: sources/bpf-next/sound/soc/tegra/tegra210_peq.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_peq.h`
- Purpose: PEQ register definitions, RAM constants, size formulas, and exported APIs for regmap init, component init, and suspend/resume save-restore.
- Important symbols: `TEGRA210_PEQ_GAIN_PARAM_SIZE_PER_CH` and `TEGRA210_PEQ_SHIFT_PARAM_SIZE_PER_CH` define the ABI size of RAM payloads per channel; `TEGRA210_PEQ_BIQUAD_INIT_STAGE` sets the default active stage count.
- Dependencies/integration: shared between OPE and PEQ; sizing constants are used directly in RAM programming loops and cache buffers.
- Risks: any change to stage-count or per-channel payload formulas would ripple into control counts, save buffers, and runtime RAM offsets.
- Study notes: PEQ uses separate RAM windows for gains and shifts, each with its own control/data register pair.

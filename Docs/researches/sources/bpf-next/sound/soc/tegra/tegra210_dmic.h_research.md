# Research: sources/bpf-next/sound/soc/tegra/tegra210_dmic.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_dmic.h`
- Purpose: DMIC register/bitfield header plus the small runtime state struct.
- Important symbols/config: TX/global/filter register offsets, control-field shifts/masks for channel select/LR polarity/OSR, `DMIC_OSR_FACTOR`, `DEFAULT_GAIN_Q23`, `MAX_BOOST_GAIN`, and enums for channel mode, OSR, and LR select.
- Dependencies/integration: `struct tegra210_dmic` stores the current control values that the `.c` file publishes through mixer controls and consumes during `hw_params()`.
- ABI/binary relevance: The filter/gain register offsets and control bit positions are the hardware programming ABI for capture behavior.
- Study notes: Because the driver struct is simple and per-instance values are all software-cached, this header is the best place to understand which user controls persist independently of the active stream.

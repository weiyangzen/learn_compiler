# Research: sources/bpf-next/sound/soc/tegra/tegra20_spdif.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_spdif.h`
- Purpose: Detailed register/bitfield description and private state struct for Tegra20 SPDIF TX/RX hardware.
- Key symbols/config: Covers control/status/strobe/FIFO/channel-status/user-data registers and all packing/bit-mode attention-level macros; `struct tegra20_spdif` stores the output clock, DMA descriptors, regmap, and reset control.
- Integration/risks/study notes: This header is unusually exhaustive and useful for hardware bring-up; some mask macros reference unprefixed shift names (`SPDIF_DATA_FIFO_CSR_*_SHIFT`), which would be a compile-time hazard if those particular macros are used later.

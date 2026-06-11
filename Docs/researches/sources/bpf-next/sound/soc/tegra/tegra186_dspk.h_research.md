# Research: sources/bpf-next/sound/soc/tegra/tegra186_dspk.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra186_dspk.h`
- Purpose: Register and bitfield definitions plus cached-state struct for the Tegra186 DSPK driver.
- Key symbols/config: Defines `CORE_CTRL` field shifts/masks, FIFO depth, OSR factor/clock ratio, enums for OSR, channel selection, and LR select, and `struct tegra186_dspk`.
- Integration/risks/study notes: Mostly a pure hardware description header; changes here directly affect clock/math and control encoding in `tegra186_dspk.c`.

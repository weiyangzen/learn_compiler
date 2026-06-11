# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_dmic.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_dmic.c`
This file provides generic platform-DMIC DAPM plumbing, not codec-specific control. `dmic_widgets` defines a `SoC DMIC` widget, `dmic_map` connects `"DMic"` to it, and `asoc_sdw_dmic_init()` installs both on the card DAPM context with clear early-return behavior if widget creation fails. Integration is straightforward ASoC DAPM setup; study note: this is the baseline DMIC path, separate from Realtek/Cirrus helpers that only annotate `card->components`.

# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs47l47.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs47l47.c`
This is the CS47L47 twin of the CS42L45 helper, with identical control flow but CS47L47-specific pin names and component strings. Key symbols are `soc_jack_pins`, `asoc_sdw_cs47l47_hs_rtd_init()`, and `asoc_sdw_cs47l47_dmic_rtd_init()`; the first sets up jack reporting, the second only brands `card->components` as `mic:cs47l47-dmic`. Integration/risk profile matches the CS42L45 file: it relies on higher-level DAPM/widget definitions elsewhere and is mostly glue plus error propagation.

# Research: sources/bpf-next/sound/soc/sdca/sdca_jack.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_jack.c`
- Purpose: SDCA jack-detection support that maps GE selected/detected mode state into DAPM routing updates and `snd_soc_jack` reports.
- Key symbols: `sdca_jack_process()` handles DETECTED_MODE IRQs, lazily finds the associated selected-mode kcontrol, updates the mux/DAPM state, and emits control notifications; `sdca_jack_report()` translates terminal types into `SND_JACK_*` bitmasks.
- Dependencies/integration: depends on GE ranges parsed from DisCo, per-interrupt `jack_state` allocated by `sdca_jack_alloc_state()`, and ASoC card/component state.
- Risks/study notes: selected-mode kcontrol lookup is name-based (`"<entity label> Selected Mode"` style), so naming consistency matters; if no kcontrol exists it writes the selected mode register directly and still reports jack state.

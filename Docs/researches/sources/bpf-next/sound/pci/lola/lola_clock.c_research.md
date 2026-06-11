# Research: sources/bpf-next/sound/pci/lola/lola_clock.c

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lola/lola_clock.c`
- Purpose: clock widget and granularity management for Lola devices.
- Key symbols/config: `lola_sample_rate_convert()` decodes Digigram’s packed rate encoding; `lola_set_granularity()` programs `LOLA_VERB_SET_GRANULARITY_STEPS`; `lola_init_clock_widget()` parses the clock list; `lola_enable_clock_events()`, `lola_set_clock_index()`, `lola_set_clock()`, and `lola_set_sample_rate()` manage active clock selection.
- Dependencies/integration: called from `lola_parse_tree()` during widget discovery and from PCM setup when stream rates are chosen. Unsolicited clock events are fed from `lola_queue_unsol_event()` in `lola.c`.
- Risks/study notes: external clocks are only accepted when already current and valid; switching logic mainly supports internal clocks plus tracking unsolicited updates for external ones. `check_gran_clock_compatibility()` is central: granularity constrains maximum usable rate, so rate and buffer geometry are not independent.

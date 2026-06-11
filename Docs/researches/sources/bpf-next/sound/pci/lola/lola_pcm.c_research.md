# Research: sources/bpf-next/sound/pci/lola/lola_pcm.c

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lola/lola_pcm.c`
- Purpose: ALSA PCM implementation for Lola streams, including BDL programming, stream grouping, sample-rate locking, synchronized trigger timing, and period updates.
- Key symbols/config: `struct lola_stream` state is driven by `lola_pcm_open()`, `lola_pcm_prepare()`, and `lola_pcm_trigger()`; `setup_bdle()` / `lola_setup_periods()` build the BDL; `lola_set_stream_config()` sends HDA verbs for format/stream-id binding; `lola_setup_controller()` programs DSD registers; `lola_pcm_update()` feeds ALSA period elapsed callbacks from IRQ context.
- Dependencies/integration: uses controller/codec helpers from `lola.c`, rate selection from `lola_clock.c`, and stream-count metadata discovered during probe. `snd_pcm_group_for_each_entry()` is used to synchronize linked streams across the same card.
- Risks/study notes: BDL capacity is tight. ALSA allows up to 8 periods, but SG fragmentation can split one period into multiple BDLEs, and `setup_bdle()` hard-fails once `LOLA_MAX_BDL_ENTRIES` is exceeded. Pointer reporting is based on the DSD `LPIB`, so it is hardware-backed, unlike some older drivers in this subset. Sample rate is effectively locked while any stream is open via `ref_count_rate`.

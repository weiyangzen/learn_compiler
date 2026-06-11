# Research: sources/bpf-next/sound/pci/lola/lola_mixer.c

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lola/lola_mixer.c`
- Purpose: pin discovery, mixer widget setup, analog gain control, digital source-gain control, and optional input SRC control for Lola boards.
- Key symbols/config: `lola_init_pin()`/`lola_init_pins()` classify pins and read amp capabilities; `lola_init_mixer_widget()` computes mixer matrix topology and masks; `lola_mixer_set_src_gain()` and `lola_mixer_set_mapping_gain()` update BAR1 mixer memory and notify firmware; `lola_create_mixer()` registers ALSA controls and seeds default routing/gain in `init_mixer_values()`.
- Dependencies/integration: relies on codec verbs from `lola.c`, hardware layout macros from `lola.h`, and BAR1 memory-mapped mixer arrays. The mixer state is part of `lola_reset_setups()` in `lola.c`.
- Risks/study notes: the destination-gain matrix controls are explicitly disabled under `#if 0` with a “FIXME: buggy mixer matrix handling” note, which is an important signal that only a subset of the hardware mixer is considered safe. Default initialization hardcodes 0 dB as raw value `336` and installs diagonal routing assumptions that are board-layout aware.

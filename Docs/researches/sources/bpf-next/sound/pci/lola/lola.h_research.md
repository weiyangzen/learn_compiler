# Research: sources/bpf-next/sound/pci/lola/lola.h

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lola/lola.h`
- Purpose: shared hardware ABI header for the Lola driver family.
- Key symbols/config: BAR0/BAR1 register offsets, DSD stream register layout, CORB/RIRB control bits, widget verbs/parameters, capability extraction macros, `struct lola`, `struct lola_stream`, `struct lola_pcm`, `struct lola_clock_widget`, and `struct lola_mixer_widget`. Helper macros like `lola_readl()` / `lola_dsd_write()` encode the MMIO access model.
- Dependencies/integration: every Lola translation unit includes this header; it is the contract between the controller, PCM, clock, mixer, and proc-debug code.
- Risks/study notes: this file is effectively the driver’s internal ABI. Fixed-size arrays (`MAX_STREAM_COUNT`, `MAX_SAMPLE_CLOCK_COUNT`, `LOLA_MIXER_DIM`) must stay consistent with hardware-reported limits validated at runtime. Small mistakes in these bit/mask macros would corrupt device programming across the whole module.

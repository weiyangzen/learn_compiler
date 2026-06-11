# Research: sources/bpf-next/sound/pci/ice1712/Makefile

Source group: `group-004247-63c5f41f54ad`
Grouped report: `Docs/researches/groups/group-004247-63c5f41f54ad_research.md`

## `sources/bpf-next/sound/pci/ice1712/Makefile`
- Build glue for the ICE1712/ICE1724 ALSA drivers; it assembles shared codec support and board-specific objects into the final modules.
- `snd-ice17xx-ak4xxx-y := ak4xxx.o` builds a shared helper object; `snd-ice1712-y` collects legacy Envy24 code; `snd-ice1724-y` collects VT1724 plus many board backends such as `amp.o` and `aureon.o`.
- Module wiring is config-driven: `CONFIG_SND_ICE1712` produces `snd-ice1712.o` + shared `snd-ice17xx-ak4xxx.o`; `CONFIG_SND_ICE1724` produces `snd-ice1724.o` + the same shared helper.
- Study note: this file shows the integration boundary clearly: `amp.c`/`aureon.c` are not standalone drivers, they are board-support slices linked into the VT1724 core.

# Research: sources/bpf-next/sound/isa/gus/gusclassic.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gusclassic.c`
- Frontend ISA driver for Gravis UltraSound Classic/ACE-style cards using the shared GF1 core.
- Handles module params, legacy auto-selection of IRQ/DMA/port, classic reset-based detection, core `snd_gus_create()`/`snd_gus_initialize()` flow, mixer/PCM/rawmidi creation, and card registration.
- `snd_gusclassic_create()` allows auto-probing across classic ports; `snd_gusclassic_detect()` just validates the reset register behavior before deeper initialization.
- Integration role: thin board wrapper over `snd-gus-lib`.
- Risks/study notes: detection rejects MAX/Extreme-class boards after init by inspecting flags set in core version logic; longname composition assumes shared core already populated identity strings.

# Research: sources/bpf-next/sound/pci/intel8x0m.c

Source group: `group-004250-37ea6782437d`
Grouped report: `Docs/researches/groups/group-004250-37ea6782437d_research.md`

## `sources/bpf-next/sound/pci/intel8x0m.c`
- Reduced sibling driver for AC’97 modem functions on related chipsets. It keeps the same general architecture as `intel8x0.c` but only exposes two mono PCM channels (modem in/out), programs `AC97_LINE1_RATE/LEVEL`, constrains rates to modem-friendly values, and marks PCMs as `SNDRV_PCM_CLASS_MODEM`.
- Dependencies and integration mirror the audio driver at a smaller scope: PCI/IRQ/PM/AC’97/PCM/proc. Risks/study notes: support is narrower and less featureful than `intel8x0.c` (no clock measurement, no VM/buggy IRQ tuning, no stream-state restore logic beyond basic reinit); several loops are still polling-based, and ALI scaffolding exists in enums/comments but is not actually enabled in the PCI ID table.

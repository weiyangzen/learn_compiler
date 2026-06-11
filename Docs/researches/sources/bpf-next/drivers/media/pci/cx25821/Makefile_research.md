# Research: sources/bpf-next/drivers/media/pci/cx25821/Makefile

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/Makefile`
Purpose: object composition for the cx25821 subsystem. Important symbols/configuration: `cx25821-y` aggregates core, card, i2c, gpio, medusa video, and V4L2 video objects; ALSA builds as separate `cx25821-alsa.o`. Integration role: confirms the driver split between bridge/core, Medusa decoder control, and user-facing capture/output/ALSA modules. Risks/study: no surprises, but it shows `cx25821-reg.h`/`cx25821-sram.h` are shared support rather than standalone objects.

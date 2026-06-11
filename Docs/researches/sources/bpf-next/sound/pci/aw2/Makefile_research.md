# Research: sources/bpf-next/sound/pci/aw2/Makefile

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/aw2/Makefile`
Purpose: Kernel build glue for the Audiowerk2 driver.

Important symbols/configuration: `snd-aw2-y := aw2-alsa.o aw2-saa7146.o`; `obj-$(CONFIG_SND_AW2) += snd-aw2.o`.

Dependencies: kbuild only.

Integration role: declares a two-object composite module controlled by `CONFIG_SND_AW2`.

Risks: none in isolation.

Study notes: `aw2-tsl.c` is not built separately because it is textually included from `aw2-saa7146.c`.

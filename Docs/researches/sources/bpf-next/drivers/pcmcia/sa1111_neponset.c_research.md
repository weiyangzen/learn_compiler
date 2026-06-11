# Research: sources/bpf-next/drivers/pcmcia/sa1111_neponset.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1111_neponset.c`
Neponset board-specific layer that uses a MAX1600 power controller on top of the SA1111 PCMCIA core. Important pieces are `neponset_pcmcia_hw_init` (bind MAX1600 channel A/B), `neponset_pcmcia_configure_socket` (delegate to SA1111 then program MAX1600), and `pcmcia_neponset_init()`. Dependencies are `max1600.h`, SA1111 core helpers, and SA11xx add-one support. Study note: this file is almost entirely power-rail adaptation; socket state and interrupts remain generic SA1111 behavior.

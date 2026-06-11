# Research: sources/bpf-next/drivers/pcmcia/sa1111_jornada720.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1111_jornada720.c`
Board-specific SA1111 PCMCIA power-control code for the Jornada720, mainly configuring per-socket power and 3V GPIOs and then delegating controller-side setup to `sa1111_pcmcia_configure_socket()`. Important symbols are `struct jornada720_data`, `jornada720_pcmcia_hw_init`, `jornada720_pcmcia_configure_socket`, and `pcmcia_jornada720_init()`. Dependencies are GPIO descriptors, SA1111 core helpers, and SA11xx socket-add helpers. Risks/study notes: `configure_socket` emits unconditional `printk(KERN_INFO)` noise, slot 1 treats 3.3V and 5V identically, and the comment explicitly questions whether the 3V control is meaningful.

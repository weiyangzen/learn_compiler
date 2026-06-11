# Research: sources/bpf-next/drivers/pcmcia/sa1111_generic.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1111_generic.h`
Defines `struct sa1111_pcmcia_socket`, the `to_skt()` helper, exported SA1111 core hooks, and board-specific init prototypes. Its role is to bridge generic SA1111 controller code with board drivers while reusing `soc_common` and `sa11xx_base`. Study note: the embedded `next` pointer explains why the core stores a linked list in device drvdata.

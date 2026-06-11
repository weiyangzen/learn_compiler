# Research: sources/bpf-next/drivers/pcmcia/sa1100_generic.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1100_generic.h`
Board-support header pulling in `soc_common.h` and `sa11xx_base.h` and declaring numerous machine-specific init entry points. Its integration role is to let legacy SA1100 board files plug into the common driver without circular includes. Study note: the file documents the breadth of board specialization still present in this subsystem.

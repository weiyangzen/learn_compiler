# Research: sources/bpf-next/drivers/pcmcia/soc_common.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/soc_common.h`
Primary shared header for SoC-integrated PCMCIA support, defining timing defaults, poll period, `struct skt_dev_info`, `struct soc_pcmcia_timing`, debug plumbing, and exported helper prototypes. It binds board/core drivers to `pcmcia/soc_common.h` types while adding Linux-internal helpers from this directory. Study note: this file is the best map of the subsystem’s layering and default timing assumptions.

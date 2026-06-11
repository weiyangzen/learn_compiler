# Research: sources/bpf-next/drivers/pcmcia/sa11xx_base.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa11xx_base.h`
Defines SA1100/SA1110 MECR bitfield macros plus inline timing conversion helpers `sa1100_pcmcia_mecr_bs()` and `sa1100_pcmcia_cmd_time()`, and exports the SA11xx core probe/add/ops functions. It is the ABI contract for board code that needs custom timing policy via `ops->get_timing`. Study note: most of the value here is understanding the MECR packing macros, since many drivers only override timing math.

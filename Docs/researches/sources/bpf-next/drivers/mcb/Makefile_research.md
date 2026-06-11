# Research: sources/bpf-next/drivers/mcb/Makefile

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/Makefile`
- Defines the MCB object graph: core bus logic is built into `mcb.o`, with carrier frontends as separate modules/objects.
- Important build wiring: `mcb-y += mcb-core.o mcb-parse.o`; `obj-$(CONFIG_MCB_PCI)` and `obj-$(CONFIG_MCB_LPC)` add the carrier drivers independently.
- Study notes: parsing logic is shared by both carriers, which is why `mcb-parse.o` is linked into the core archive rather than the individual carrier objects.

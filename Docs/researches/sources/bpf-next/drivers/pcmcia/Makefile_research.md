# Research: sources/bpf-next/drivers/pcmcia/Makefile

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/Makefile`
Purpose: Build map for PCMCIA core, resource manager, and platform/bridge drivers. Important composition: `pcmcia_core.o` from `cs.o` and `socket_sysfs.o` plus optional `cardbus.o`; `pcmcia.o` from `ds.o`, `pcmcia_resource.o`, `cistpl.o`, `pcmcia_cis.o`; `pcmcia_rsrc.o` optionally adds `rsrc_nonstatic.o`; platform drivers are keyed by their `CONFIG_*` symbols. Dependencies: directly mirrors `Kconfig` and encodes multi-object modules such as `sa1111_cs` and `sa1100_cs`. Integration role: shows the subsystem split between socket/core management, 16-bit driver-services/CIS parsing, and separate socket-controller implementations. Risks/study notes: `obj-$(CONFIG_PCMCIA_PXA2XX)` pulls `pxa2xx_base.o $(pxa2xx-obj-y)`, so board-specific objects are folded into one module; `pcmcia_core` exists even without 16-bit `pcmcia`.

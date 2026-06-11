# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/Makefile

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/Makefile`
- Purpose: object composition for the AF/admin-function subdirectory.
- Important symbols/config: `rvu_mbox-y := mbox.o rvu_trace.o`; `rvu_af-y` aggregates the large AF stack, including CGX, NPA/NIX/NPC, devlink, SDP, switch/rep, MCS, and CN20K-specific objects (`cn20k/mbox_init.o`, `cn20k/nix.o`, `cn20k/debugfs.o`, `cn20k/npa.o`, `cn20k/npc.o`).
- Dependencies/integration/risk: `ccflags-y += -I$(src)` makes local headers visible across the directory. Study note: this file is the quickest map of AF subsystem decomposition and where CN20K support plugs into the generic RVU core.

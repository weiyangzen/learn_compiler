# Research: sources/bpf-next/drivers/ata/pata_parport/fit3.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/fit3.c`
Protocol driver for newer FIT adapters, adding 8-bit and EPP support over the older FIT2 model. Key parts are the mode-dependent register and block accessors, custom port-7 helpers `w7/r7`, and a simple connect/disconnect handshake keyed off `pi->mode`. It integrates as a standard `pi_protocol` module under the shared parport ATA framework. Risks/study notes: the code is compact but still mode-fragile, and unlike some other backends it does not include explicit probe/test hooks, so successful use relies more heavily on the shared core’s generic probing.

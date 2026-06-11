# Research: sources/bpf-next/drivers/peci/controller/Makefile

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/peci/controller/Makefile`
Minimal controller build map: `peci-aspeed.o` behind `CONFIG_PECI_ASPEED` and `peci-npcm.o` behind `CONFIG_PECI_NPCM`. Its role is simply to connect the Kconfig symbols to controller objects. Study note: no multi-object controller modules here; each adapter is a single translation unit.

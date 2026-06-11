# Research: sources/bpf-next/arch/mips/lantiq/falcon/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/falcon/Makefile`
Purpose: Falcon SoC build list.

Important symbols/configuration: builds `prom.o reset.o sysctrl.o`.

Dependencies/integration: selected only under `CONFIG_SOC_FALCON`.

Risks: none.

Study notes: Falcon support is much smaller than XWAY in this subset.

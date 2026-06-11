# Research: sources/bpf-next/arch/mips/lantiq/xway/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/Makefile`
Purpose: XWAY-family build list.

Important symbols/configuration: builds `prom.o sysctrl.o clk.o dma.o gptu.o dcdc.o vmmc.o`.

Dependencies/integration: selected by `CONFIG_SOC_TYPE_XWAY`.

Risks: none.

Study notes: XWAY support is broader and includes platform drivers for DMA, GPTU, DCDC, and VMMC.

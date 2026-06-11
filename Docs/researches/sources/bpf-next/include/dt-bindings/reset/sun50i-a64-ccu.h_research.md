# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-a64-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a64-ccu.h`
Purpose: Allwinner A64 reset bindings for USB, DRAM/MBUS, and bus-level resets across media, storage, display, and serial peripherals. Important symbols use the common `RST_BUS_*` style plus `RST_DRAM` and `RST_MBUS`. Dependencies/integration: flat CCU reset namespace used by A64 DTS. Risks/study notes: the header combines PHY resets, global memory resets, and bus resets in one numbering space.

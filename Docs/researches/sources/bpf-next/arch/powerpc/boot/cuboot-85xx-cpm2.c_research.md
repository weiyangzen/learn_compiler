# Research: sources/bpf-next/arch/powerpc/boot/cuboot-85xx-cpm2.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-85xx-cpm2.c`
Legacy U-Boot compatibility wrapper for 85xx boards with CPM2. It fixes memory, three Ethernet MAC aliases, CPU/bus clocks, SoC/serial `clock-frequency`, and additionally programs the CPM2 BRG node’s clock from `bd.bi_brgfreq`.

Dependencies are `TARGET_85xx`/`TARGET_CPM2` bootloader structs and the generic DT helper layer. Integration role: boot-time adaptation for a board family that needs both standard SoC clocks and CPM-specific BRG clock publication. Risk: clock propagation depends on locating compatible nodes exactly as expected in the DT.

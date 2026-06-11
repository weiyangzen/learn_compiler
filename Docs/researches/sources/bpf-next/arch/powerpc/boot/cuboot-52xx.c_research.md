# Research: sources/bpf-next/arch/powerpc/boot/cuboot-52xx.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-52xx.c`
Old U-Boot compatibility wrapper for MPC5200-class boards. It captures bootloader `bd_t`, fixes up memory, MACs, CPU/bus clocks, and updates the SoC node’s `bus-frequency`/`system-frequency` using an IMMR register-derived divider, then installs those fixups after FDT and serial init.

Dependencies are `cuboot.h`, legacy `ppcboot.h` data layout, and device-tree helper APIs. Integration role: board-family bridge from legacy U-Boot parameter passing into modern FDT-based kernel boot expectations. Risk: SoC-node lookup falls back across several compatible strings because DTS naming is inconsistent.

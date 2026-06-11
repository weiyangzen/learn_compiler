# Research: sources/bpf-next/arch/powerpc/platforms/512x/mpc5121_ads.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/mpc5121_ads.c`
Purpose: board file for Freescale MPC5121 ADS, layering CPLD support on top of shared MPC512x init. Important symbols: `mpc5121_ads_setup_arch()` maps CPLD regs before shared setup, `mpc5121_ads_setup_pci()` discovers PCI bridges, `mpc5121_ads_init_IRQ()` chains CPLD PIC init after IPIC init, and `mpc5121_ads_probe()` performs very-early shared init. Dependencies include shared helpers from `mpc512x.h`, ADS CPLD APIs, IPIC, and FSL PCI bridge setup. Integration role: a standard `define_machine` tying board-specific arch/IRQ/PHB hooks into the generic MPC512x lifecycle. Study note: very-early probe explicitly assumes MMU off and unflattened DT, matching the shared early-init contract.

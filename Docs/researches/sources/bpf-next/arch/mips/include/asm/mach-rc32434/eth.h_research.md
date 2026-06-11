# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/eth.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/eth.h`
Purpose: register map and descriptor-status definitions for the RC32434 Ethernet MAC. Important content includes `struct eth_regs`, MAC/MII/register bit masks, and Rx/Tx `devcs` flag definitions used with DMA descriptors; it is largely standalone beyond `u32`. Integration is MAC driver bring-up, PHY access, address filtering, and DMA status decoding; visible risks are naming inconsistencies in the `ETH_CFSA*` macros and a very register-layout-dependent struct that must match hardware exactly.

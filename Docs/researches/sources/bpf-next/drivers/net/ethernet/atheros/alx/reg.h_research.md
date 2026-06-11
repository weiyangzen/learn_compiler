# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/reg.h

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/reg.h`
Purpose: pure register/bitfield map for the `alx` PCIe Ethernet MAC/PHY family (`AR8161/62`, `AR8171/72`, `E2200/2400/2500`), covering PCI config, MAC/DMA, RSS/MSI-X, WoL, MIB counters, and PHY debug/extended MDIO space.
Important symbols/configuration: device IDs and revision encoding (`ALX_PCI_REVID_SHIFT`, `ALX_REV_*`), core control blocks (`ALX_MASTER`, `ALX_PMCTRL`, `ALX_MAC_CTRL`, `ALX_DMA`, `ALX_ISR/IMR`), ring/register addresses, WoL pattern tables, and PHY/MIIDBG constants. Dependency is the kernel `BIT()` macro and consumers in the `alx` driver; study it as a hardware ABI, with care around revision-gated comments (“for B0”, “for C0+”) because wrong macro selection would program incompatible silicon state.

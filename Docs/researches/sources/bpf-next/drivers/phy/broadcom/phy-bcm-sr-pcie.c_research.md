# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-pcie.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-pcie.c`
- Purpose: Stingray PCIe PHY provider for up to nine PHYs, where availability depends on a hardware PIPEMUX strap and one special PAXC PHY has separate power checks.
- Important symbols: `pipemux_table[]` maps strap value to a bitmap of RC-capable cores. `pcie_core_is_for_rc()` decides whether a given PHY should initialize successfully. `sr_paxc_phy_init()` checks MHB power-good bits for the ninth PHY.
- Dependencies: base MMIO plus syscon phandles `"brcm,sr-cdru"` and `"brcm,sr-mhb"`, generic PHY API. Xlate uses phandle arg index to choose one of nine PHYs.
- Integration role: acts as a policy gate for PCIe core bring-up; consumers get a PHY object, but `init()` may fail with `-ENODEV` if the hardware strap assigned that core to endpoint mode or disabled it.
- Risks: correct operation depends entirely on accurate `pipemux_table[]` encoding. Invalid strap values abort probe. No dynamic reconfiguration of PIPEMUX is attempted.
- Study notes: this is a topology-discovery driver more than a traditional PHY programming driver.

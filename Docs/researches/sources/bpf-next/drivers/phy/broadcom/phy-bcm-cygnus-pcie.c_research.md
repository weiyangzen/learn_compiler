# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-cygnus-pcie.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-cygnus-pcie.c`
- Purpose: Cygnus PCIe PHY driver managing up to two PHY child nodes by toggling per-PHY IDDQ bits in one shared config register.
- Important symbols: `cygnus_pcie_phy_core` owns MMIO base and mutex; `cygnus_pcie_power_config()` clears/sets `PCIE{0,1}_PHY_IDDQ_SHIFT` bits and delays 50 ms on enable.
- Dependencies: generic PHY API, child DT nodes with `reg` IDs, simple MMIO. Compatible is `"brcm,cygnus-pcie-phy"`.
- Integration role: exposes multiple PHYs from one platform device; each child node gets its own `struct phy`, but all funnel through the shared register and mutex.
- Risks: only IDs 0 and 1 are valid; malformed child nodes fail probe. There is no explicit reset or reference-clock handling here, so larger PCIe bring-up lives elsewhere.
- Study notes: child-node enumeration is the interesting part; this driver is closer to a small multiplexer than a full PHY calibration block.

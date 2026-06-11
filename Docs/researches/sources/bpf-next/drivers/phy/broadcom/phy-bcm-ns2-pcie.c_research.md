# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-pcie.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-pcie.c`
- Purpose: Northstar2 PCIe PHY init over MDIO, limited to setting the 100 MHz reference clock amplitude.
- Important symbols: `ns2_pci_phy_init()` selects `PLL_AFE1_100MHZ_BLK` page and writes `PLL_CLK_AMP_2P05V`.
- Dependencies: MDIO device, generic PHY API, compatible `"brcm,ns2-pcie-phy"`.
- Integration role: lightweight MDIO-backed PHY provider for PCIe consumers.
- Risks: very narrow functionality; if more setup is needed on some boards, it is not modeled here. Only two MDIO writes are performed, with plain error propagation.
- Study notes: useful mainly as a contrast with more complex Broadcom PHYs; this one is effectively a single calibration knob.

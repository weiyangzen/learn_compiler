# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb3.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb3.c`
- Purpose: Northstar USB3 PHY init via MDIO transactions, with separate sequences for AX and BX families.
- Important symbols: `bcm_ns_usb3_phy_init_ns_{ax,bx}()` program PHY internal blocks (`PLL30`, `PIPE`, `TX_PMD`) by first selecting a block page through `BCM_NS_USB3_PHY_BASE_ADDR_REG`. BX does a fuller PLL/PLL monitor/LFPS recipe; AX is shorter.
- Dependencies: MDIO device transport, BCMA reset register for the USB3 system soft reset, family selection from OF match data.
- Integration role: the PHY itself is created from the MDIO device probe, not a platform device; consumers use generic PHY, while MDIO carries the low-level access path.
- Risks: most `bcm_ns_usb3_mdio_phy_write()` calls ignore return values after the first block-select, so partial failures can go unnoticed. Family mismatch hits `WARN_ON(1)` and returns `-ENOTSUPP`.
- Study notes: the unusual part is that the USB3 PHY is surfaced as an MDIO-driven PHY provider instead of using direct MMIO access.

# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.h

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.h`
- Purpose: tiny public header for the EMAC PHY setup routine.
- Important symbols: forward declaration `struct emac_adapter;` and prototype `int emac_phy_config(struct platform_device *pdev, struct emac_adapter *adpt);`.
- Dependencies: intentionally minimal; it lets the core driver call PHY setup without importing MDIO implementation details.
- Integration role: boundary between generic EMAC driver code and `emac-phy.c`.
- Risks: none visible.
- Study notes: this header is purely declarative; the meaningful behavior is all in `emac-phy.c`.

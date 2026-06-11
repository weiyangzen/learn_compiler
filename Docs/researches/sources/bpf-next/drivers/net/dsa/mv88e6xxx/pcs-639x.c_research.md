# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/pcs-639x.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/pcs-639x.c`
- Purpose: implements richer Clause 45 PCS support for 6390/6393x families, covering both SGMII-like and 10G/XG/USXGMII modes plus multiple hardware errata workarounds.
- Important symbols: `struct mv88e639x_pcs` holds two `phylink_pcs` instances (`sgmii_pcs`, `xg_pcs`), one mdio endpoint, IRQ state, and errata flags; `mv88e639x_pcs_select()` chooses PCS by interface mode; family-specific pre/post-config hooks apply errata `3.14`, `4.6`, `4.8`, `5.2`, and the 2500BASE-X in-band AN workaround.
- Integration: depends on serdes lane mapping, default MDIO bus, phylink PCS callbacks, and vendor-specific C45 register definitions from other headers.
- Risks and study notes: power sequencing is mode-sensitive, especially on 6393x where the lane must be powered down during CMODE changes; `handle_irq` is switched dynamically to the active PCS flavor, so wrong mode selection could mis-handle interrupts.

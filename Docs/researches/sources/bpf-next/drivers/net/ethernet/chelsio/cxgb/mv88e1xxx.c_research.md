# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.c

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.c`
- Purpose: Marvell 88E1xxx copper PHY driver implementing reset, interrupt control, autonegotiation, advertisement, crossover/downshift tuning, loopback, and link-status queries through the `cphy` abstraction.
- Important symbols/configuration: helper MDIO bit twiddlers `mdio_set_bit()`/`mdio_clear_bit()`; interrupt mask `INTR_ENABLE_MASK`; key ops `mv88e1xxx_set_speed_duplex()`, `_autoneg_enable()`, `_advertise()`, `_get_link_status()`, `_interrupt_handler()`; exported factory `t1_mv88e1xxx_ops`.
- Dependencies/integration: relies on generic/simple MDIO helpers from `cphy.h`, board capabilities from `common.h`, and Elmer0 interrupt bits from `elmer0.h`. `mv88e1xxx_phy_create()` applies board-specific PHY tuning, enables downshift, and sets LED mode for T2.
- Risks/study notes: most MDIO read/write return values are ignored, so error propagation is weak; `wait` in reset is unused; the interrupt handler reads `MV88E1XXX_SPECIFIC_STATUS_REGISTER` but tests it with `MV88E1XXX_INTR_LINK_CHNG`, which is an interrupt-bit name rather than the status macro `V_PSSR_LINK`, so that path deserves extra scrutiny.

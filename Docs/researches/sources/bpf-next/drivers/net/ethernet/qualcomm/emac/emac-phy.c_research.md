# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.c`
- Purpose: MDIO bus implementation and external PHY discovery/attachment for EMAC.
- Important symbols: MDIO register offsets/macros (`EMAC_MDIO_CTRL`, `EMAC_PHY_STS`, `MDIO_*`, `PHY_ADDR_*`), low-level bus ops `emac_mdio_read()` / `emac_mdio_write()`, and public setup function `emac_phy_config()`.
- Dependencies: Linux MDIO/PHY/of/acpi/iopoll APIs and `struct emac_adapter` from `emac.h`. Uses `readl_poll_timeout()` to wait for MDIO command completion.
- Integration role: probe-time PHY layer hookup. It instantiates and registers an MDIO bus, then resolves a PHY either from ACPI properties or DT `phy-handle`.
- Risks: only clause-22-style 5-bit register addressing is visible here; no clause-45 path is implemented. ACPI flow manually `get_device()`s the PHY device to match DT’s refcount behavior, so teardown code elsewhere must drop that reference correctly.
- Study notes: ACPI path falls back to `phy_find_first()` if no `phy-channel` property exists, assuming a single-PHY bus; DT path uses `of_mdiobus_register()` plus `of_phy_find_device()`.

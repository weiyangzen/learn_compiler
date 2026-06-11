# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mdio.c

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mdio.c`
Purpose: Clause 22/Clause 45 MDIO bus implementation for SXGBE, including low-level register sequencing, busy-wait polling, and mii_bus registration.

- Important symbols/config: `SXGBE_SMA_{WRITE,PREAD,READ}_CMD`, `SXGBE_MII_BUSY`, `sxgbe_mdio_access_c22()`, `sxgbe_mdio_access_c45()`, and public `sxgbe_mdio_register()/sxgbe_mdio_unregister()`.
- Dependencies: `struct sxgbe_priv_data` for `ioaddr`, `clk_csr`, and `hw->mii` register offsets; Linux PHY/MDIO core (`mii_bus`, `mdiobus_register`, `mdiobus_get_phy`); register constants from `sxgbe_reg.h`.
- Integration role: provides the PHY-management backend used by `sxgbe_main.c` during probe and PHY attach. It bridges generic kernel PHY operations to SXGBE SMA register accesses.
- Visible risks: `sxgbe_mdio_register()` assumes `priv->plat->mdio_bus_data` is non-NULL; it computes an IRQ list but never assigns it to `mdio_bus->irq`, so PHY IRQ wiring looks incomplete; Clause 22 access hard-rejects PHY addresses `>= 4`, reflecting hardware limits that callers must know.
- Study notes: Clause 22 writes a bitmask into `SXGBE_MDIO_CLAUSE22_PORT_REG`, while Clause 45 uses `devad` in the address register. Busy-wait timeout is long (`3 * HZ`) and central to all transactions.

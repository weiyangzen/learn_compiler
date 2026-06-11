# Research: sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx_phy.c

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_mpc52xx_phy.c`
Purpose: MDIO bus driver for MPC52xx FEC hardware, split from the MAC driver so it can be registered first when enabled.

Important symbols/configuration:
- `struct mpc52xx_fec_mdio_priv` only carries mapped register access.
- `mpc52xx_fec_mdio_transfer` builds clause-22 MII frames using `FEC_MII_*` bit macros, writes `mii_data`, then polls `FEC_IEVENT_MII`.
- `mpc52xx_fec_mdio_probe` allocates `mii_bus`, maps registers from DT resource 0, sets `mii_speed`, and registers the bus with `of_mdiobus_register`.
- The exported `platform_driver mpc52xx_fec_mdio_driver` is intended for coordinated registration from the main module.

Dependencies:
- Uses OF/MDIO core APIs and the MPC52xx bus-frequency helper.
- Relies on register and bit definitions from `fec_mpc52xx.h`.

Integration role:
- Supplies the PHY-management bus for boards using the standalone MDIO compatible strings in `mpc52xx_fec_mdio_match`.
- Optional registration is controlled in `fec_mpc52xx.c` via `CONFIG_FEC_MPC52xx_MDIO`.

Risks:
- Polling waits only three 1 ms sleeps, which is simple but crude; timeout tuning is minimal.
- Only clause-22 read/write is visible here; no clause-45 support exists in this implementation.

Study notes:
- The MDIO bus is a separate platform device and not implicitly owned by the MAC driver.
- Registration ordering matters because the MAC driver expects this bus to exist first when that configuration is used.

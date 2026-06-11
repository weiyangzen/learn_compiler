# Research: sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_mdio.c

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_mdio.c`
Purpose: MDIO bus implementation layered on LL TEMAC’s indirect register access mechanism.

Important symbols/configuration:
- `temac_mdio_read()` writes `(phy_id << 5) | reg` into `XTE_LSW0_OFFSET`, then triggers/reads through `XTE_MIIMAI_OFFSET`.
- `temac_mdio_write()` writes data to `XTE_MGTDR_OFFSET`, then the address to `XTE_MIIMAI_OFFSET`.
- `temac_mdio_setup()` computes the MDIO clock divisor from `clock-frequency` or platform data, enables MDIO via `XTE_MC_OFFSET`, allocates a `mii_bus`, and registers it with `of_mdiobus_register()`.

Dependencies:
- Shared `temac_local`, indirect-lock discipline from `ll_temac.h`, PHYLIB, OF/platform data.

Integration role:
- Supplies the `mii_bus` used by `ll_temac_main.c` to connect to a PHY via DT `phy-handle` or platform data.

Risks:
- Clock divisor computation clamps aggressively but assumes the input is the bus clock; bad platform data directly affects MDIO timing.
- Bus registration uses `of_mdiobus_register(bus, np)` with the TEMAC node, so DT layout must be consistent with PHY child expectations.

Study notes:
- This file is small but central: all PHY control for LL TEMAC flows through these indirect MDIO accesses.

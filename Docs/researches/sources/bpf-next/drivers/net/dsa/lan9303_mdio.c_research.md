# Research: sources/bpf-next/drivers/net/dsa/lan9303_mdio.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lan9303_mdio.c`
- Purpose: MDIO-managed transport binding for LAN9303/LAN9354.
- Important symbols:
  - `PHY_ADDR()` / `PHY_REG()` translate byte-addressed switch registers into 16-bit MDIO transactions.
  - Custom regmap callbacks `lan9303_mdio_read/write()` split/join 32-bit switch registers across two MDIO reads/writes under `mdio_lock`.
  - `lan9303_mdio_phy_ops` provides direct nested MDIO access for external/internal PHYs.
  - OF matches include `"smsc,lan9303-mdio"` and `"microchip,lan9354-mdio"`.
- Dependencies/integration:
  - Uses generic `devm_regmap_init()` with function-backed regmap instead of MMIO/I2C helpers.
  - Delegates common lifecycle to `lan9303_probe/remove/shutdown`.
- Risks:
  - Read/write helpers assume split 16-bit accesses are always coherent; there is no retry/verification around paired transfers.
  - No device ID table, only OF matching.
- Study notes:
  - MDIO-managed mode avoids the core’s indirect PMI PHY path by supplying bus-native PHY read/write callbacks.

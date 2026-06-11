# Research: sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.c`
Purpose: MDIO transport backend for Realtek switch families using the shared `rtl83xx`/`realtek_priv` infrastructure.

- Important symbols: MDIO indirect access registers (`REALTEK_MDIO_*`), `realtek_mdio_write`, `realtek_mdio_read`, `realtek_mdio_probe/remove/shutdown`, `realtek_mdio_info`.
- Dependencies: `realtek.h`, `realtek-mdio.h`, `rtl83xx.h`, regmap, mdiobus locking.
- Integration role: provides `reg_read`/`reg_write` callbacks for the common probe path, then registers/unregisters the DSA switch through shared helpers.
- Transport model: register access is not direct clause-22 PHY access; it writes an opcode/address/data sequence into reserved MDIO registers at the switch’s MDIO address.
- Locking: all bus accesses are serialized with `bus->mdio_lock`.
- Risks: no polling/ack phase is visible, so correctness depends on the device’s indirect MDIO interface being synchronous enough for immediate readback after command issue.
- Study notes: much thinner than the QCA transport code because most policy is delegated to common Realtek infrastructure not shown here.

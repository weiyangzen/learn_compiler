# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_mdio.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_mdio.c`
Purpose: exposes internal MDIO-accessible blocks over software-created `mii_bus` instances: PCS/XPCS access and SJA1110 internal BASE-TX / BASE-T1 MDIO buses.

Important symbols/configuration: `sja1105_pcs_mdio_read_c45` / `_write_c45` handle SJA1105R/S XPCS access via direct SPI-mapped vendor MMDs; `sja1110_pcs_mdio_read_c45` / `_write_c45` add a banked addressing scheme using `SJA1110_PCS_BANK_REG`; `sja1105_base_t1_encode_addr` and related C22/C45 helpers implement the encoded MDIO-over-SPI command format for internal 100BASE-T1 PHYs; `sja1105_mdiobus_*_register/unregister` manage bus creation; `sja1105_mdiobus_register` is the public coordinator.

Dependencies: uses Linux MDIO/PCS/XPCS frameworks, OF child discovery for `"mdios"` and compatible internal-bus nodes, `priv->info->regs` for base addresses, and SPI helpers `sja1105_xfer_u32`.

Integration role: lets phylink/XPCS logic and internal PHY access work through standard MDIO abstractions even though underlying transport is SPI. `sja1105_main.c` calls register/unregister during setup/teardown.

Risks: address translation is chip-specific and easy to break, especially SJA1110 bank/offset math and the reserved `0xff` offset. PCS presence is gated by `regs->pcs_base[phy] != SJA1105_RSV_ADDR`; wrong tables in `sja1105_info` would expose nonexistent hardware. Some PCS reads return synthetic PHY IDs for probing compatibility.

Study notes: there are three distinct MDIO backends here: SJA1105 PCS, SJA1110 PCS, and SJA1110 internal PHY buses. The creation path is layered so PCS can exist even without DT-declared internal MDIO child buses.

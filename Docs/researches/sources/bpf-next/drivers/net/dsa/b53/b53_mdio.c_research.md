# Research: sources/bpf-next/drivers/net/dsa/b53/b53_mdio.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_mdio.c`
- Purpose: MDIO-backed B53 transport driver plus MDIO register-access implementation.
- Important symbols: `b53_mdio_op()` performs pseudo-PHY page/reg command sequencing through `REG_MII_PAGE`, `REG_MII_ADDR`, and `REG_MII_DATA*`; `b53_mdio_ops` exposes typed read/write callbacks for the common core. `b53_mdio_probe()` validates Broadcom OUIs, allocates a `b53_device`, and registers the switch.
- Dependencies/integration: uses `mdiobus_*_nested()` on Broadcom pseudo-PHY address `BRCM_PSEUDO_PHY_ADDR`, ties into the MDIO device model via `mdio_module_driver`, and hands the resulting `b53_io_ops` to `b53_switch_alloc()/register()`.
- Risks/study notes: page caching via `dev->current_page` is stateful and bus-shared correctness depends on the core mutex wrappers. There is a special `bcm7445d0` deferral path to avoid probing from the wrong MDIO controller. Note the split between `dev->priv` and `dev->bus`; switch register access uses `priv`, PHY register writes use `dev->bus`.

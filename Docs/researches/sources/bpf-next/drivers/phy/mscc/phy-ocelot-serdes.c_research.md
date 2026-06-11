# Research: sources/bpf-next/drivers/phy/mscc/phy-ocelot-serdes.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/mscc/phy-ocelot-serdes.c`
SerDes mux and initialization driver for Microsemi Ocelot HSIO. It exposes multiple PHY instances, one per SerDes macro, and configures muxing plus analog init when a consumer sets mode.

Important symbols:
- `struct serdes_ctrl`: shared regmap and PHY array.
- `struct serdes_macro`: per-PHY SerDes index, claimed port, backpointer.
- `serdes_init_s6g()` / `serdes_init_s1g()`: hardware bring-up sequences for 6G and 1G macros.
- MCB helpers `serdes_commit_mcb_*()` / `serdes_update_mcb_*()` that trigger read/write one-shot transactions.
- `struct serdes_mux` and `ocelot_serdes_muxes[]`: static routing table from `(idx, port, mode, submode)` to `HSIO_HW_CFG` bit settings.
- `serdes_set_mode()`: main mode application entry point.
- `serdes_simple_xlate()`: OF translator that binds a consumer `(port, idx)` to a PHY instance.

Dependencies:
- `regmap` via syscon or named IORESOURCE fallback.
- Ocelot HSIO register definitions from `<soc/mscc/ocelot_hsio.h>`.
- DT PHY binding constants from `<dt-bindings/phy/phy-ocelot-serdes.h>`.

Integration role:
- Acts as both mux controller and PHY init driver.
- Consumers first obtain a PHY by DT phandle args, which stores a port assignment in `serdes_macro`.
- Later `phy_set_mode()` reprograms `HSIO_HW_CFG` and runs the appropriate analog init path.

Risks:
- Only `PHY_MODE_ETHERNET` is accepted in `serdes_set_mode()`, even though a PCIe mux entry exists; the PCIe path currently returns `-EOPNOTSUPP`.
- Port ownership is effectively stored in mutable per-PHY state; repeated cross-consumer use can fail with `-EBUSY`.
- Initialization sequences are register-dense and timing-based (`msleep(20)`, `msleep(60)`) with little validation beyond MCB transaction completion.

Study notes: the key abstraction is `ocelot_serdes_muxes[]`. Understand that table first; the rest of the file is the per-macro programming sequence selected after muxing.

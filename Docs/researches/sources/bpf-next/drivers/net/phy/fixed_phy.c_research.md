# Research: sources/bpf-next/drivers/net/phy/fixed_phy.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/fixed_phy.c`
- Purpose: emulated fixed-MDIO bus for pseudo PHYs whose link/speed/duplex are software-defined rather than backed by real MDIO hardware.
- Important symbols/config: `NUM_FP` limits the pool to 8 pseudo-PHYs; `struct fixed_phy` stores current `fixed_phy_status`, owning `phy_device`, and optional `link_update()` callback; `fixed_mdio_read()` synthesizes register values through `swphy_read_reg()`.
- Dependencies: phylib bus/device registration, OF node ownership, bitmap allocation helpers, and local `swphy.h` emulation helpers. Exported APIs: `fixed_phy_register`, `fixed_phy_unregister`, `fixed_phy_change_carrier`, `fixed_phy_set_link_update`.
- Integration role: module init registers a synthetic `mii_bus` named `"fixed-0"`. Consumers register fixed PHYs against it and then use normal phylib attachment flows; reads funnel through `swphy_read_reg()` based on the stored status.
- Risks: hard cap of 8 entries; global singleton bus/state means no namespace isolation. `fixed_phy_register()` forcibly sets `status.link = true`, overriding caller-provided link state. Writes are ignored entirely, which is fine for fixed links but important for debugging expectations.
- Study notes: this file is infrastructure, not vendor hardware support. The synthetic bus only becomes usable after `mdiobus_register()`, so callers may see `-EPROBE_DEFER`.

# Research: sources/bpf-next/drivers/net/phy/phylib-internal.h

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phylib-internal.h`
- Purpose: internal cross-file header for phylib-private declarations not meant as the public driver API surface.
- Important symbols/config: externs for `mdio_bus_type` and `mdio_bus_class`; helper prototypes for supported-speed enumeration, OF-based PHY policy setup, speed-down/downshift helpers, MDIO device register/unregister, and `genphy_c45_read_eee_adv`.
- Dependencies: forward declarations only; this header binds implementation units like `phy.c`, `phy-core.c`, and `phy_device.c`.
- Integration role: keeps private subsystem seams out of the public header while still sharing necessary declarations inside `drivers/net/phy/`.
- Risks: purely declarative, but any prototype drift would break internal call sites; its small size highlights which helpers are intentionally private versus exported.
- Study notes: if a symbol appears here instead of `phylib.h`, it is meant for phylib internals rather than general PHY driver consumption.

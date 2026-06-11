# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.c`
- Purpose: full DSA subdriver for RTL8366RB, handling detection, reset, vendor jam-table initialization, CPU tagging, VLAN tables, IRQ cascade, phylink, bridging/isolation, MTU, and PHY register access.
- Important symbols/configuration: very large register/mask set for switch global config, port control, VLAN/MC tables, MIBs, IRQs, LED registers, and PHY access; `rtl8366rb_mib_counters[]` describes ethtool stats; multiple `rtl8366rb_init_jam_*` tables choose silicon/router-specific initialization; `rtl8366rb_variant` wires the driver into the Realtek framework.
- Dependencies: DSA, phylink, regmap, IRQ domain, OF IRQs, bridge/VLAN APIs, shared helpers from `rtl8366-core.c`, common Realtek frontend code, and optional LED support through `rtl8366rb_setup_leds()`.
- Integration role: implements chip-specific `realtek_ops` primitives consumed by the common RTL8366 helpers, and chip-specific `dsa_switch_ops` for bridge join/leave, VLAN filtering, STP, fast-age, MTU, and port enable/disable; registers both SMI and MDIO management transports.
- Risks: initialization is heavily vendor-sequence-driven and even board-specific via `of_machine_is_compatible`; CPU MAC address is randomized each boot; VLAN validity changes depending on 4K mode; bridging is enforced by port-isolation registers rather than full switch fabric configuration; IRQ trigger switch lacks an explicit default/error branch for unsupported trigger types.
- Study notes: key flows are `rtl8366rb_setup()`, the VLAN table helpers, and the bridge join/leave isolation logic. Compare with `rtl8366-core.c` to separate generic VLAN logic from chip register encoding.

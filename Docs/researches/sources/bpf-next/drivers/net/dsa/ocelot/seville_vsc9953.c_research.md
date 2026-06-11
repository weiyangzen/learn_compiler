# Research: sources/bpf-next/drivers/net/dsa/ocelot/seville_vsc9953.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/seville_vsc9953.c`
Purpose: chip description and platform glue for the Microchip/Microsemi Seville VSC9953 DSA switch, built on the common `felix`/`ocelot` infrastructure.

- Important symbols: `VSC9953_NUM_PORTS`, policer ranges, `vsc9953_port_modes`, large per-block register maps (`vsc9953_*_regmap`), `vsc9953_regfields`, VCAP key/action layouts, `vsc9953_vcap_props`, `vsc9953_reset`, `vsc9953_mdio_bus_alloc`, `seville_info_vsc9953`.
- Configuration/data model: this file mostly supplies static hardware metadata: target resources, target-to-resource names, bitfield descriptions, per-VCAP layout, and port mode capabilities. Ports 0-7 are SERDES-capable; 8-9 are internal.
- Dependencies: `soc/mscc/ocelot*`, `felix.h`, DSA core, phylink PCS (`pcs-lynx`), internal MDIO setup via `mscc_miim_setup`.
- Integration role: `seville_probe()` obtains a single MMIO resource and registers the switch through `felix_register_switch(..., DSA_TAG_PROTO_SEVILLE, &seville_info_vsc9953)`. Runtime behavior is mostly delegated to generic Felix/Ocelot code using the metadata here.
- Reset flow: software reset through `GCB_SOFT_RST_SWC_RST`, SRAM init through `SYS_RESET_CFG_MEM_ENA/MEM_INIT`, then `CORE_ENA`. Polling uses `readx_poll_timeout`.
- Risks: heavy reliance on correct static offsets/bitfield definitions; a wrong offset silently corrupts unrelated hardware state. `vsc9953_mdio_bus_alloc()` ignores PCS creation failures per-port, so missing PCS instances can degrade features without failing probe.
- Study notes: this is primarily a “hardware description” source, not a policy-heavy driver. For behavior, the next place to read is common Felix/Ocelot code that consumes these maps and VCAP descriptors.

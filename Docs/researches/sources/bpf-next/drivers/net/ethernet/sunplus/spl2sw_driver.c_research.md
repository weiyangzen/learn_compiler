# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_driver.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_driver.c`
Top-level platform/netdev glue for the Sunplus MAC: probe/remove, open/stop, transmit, MAC address sourcing from nvmem, DT child-port discovery, and per-port netdev registration. It integrates descriptors, MAC programming, MDIO, PHY, IRQ, and NAPI, but visible failure paths after `spl2sw_descs_init()` leak descriptor resources, and successful DT node lookups (`ethernet-ports`, `phy-handle`) are not visibly `of_node_put()`'d.

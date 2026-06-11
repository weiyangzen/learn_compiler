# Research: sources/bpf-next/drivers/pnp/isapnp/core.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/isapnp/core.c`
Purpose: full low-level ISA PnP discovery and configuration engine using raw I/O ports and serial resource-tag parsing. Important symbols: isolation helpers (`isapnp_key`, `isapnp_isolate`, `isapnp_next_rdp`), parsers for logical-device/resource tags, config accessors for activate/deactivate and register reads/writes, and protocol callbacks `isapnp_get_resources()/set_resources()/disable_resources()`. Dependencies/integration: registers `isapnp_protocol`, builds `pnp_card`/`pnp_dev` objects from the card resource map, and initializes at `device_initcall`. Risks/study notes: timing-sensitive port sequences and RDP selection are hardware-fragile by design; `isapnp_set_resources()` explicitly notes 32-bit memory resources are not handled correctly.

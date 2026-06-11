# Research: sources/bpf-next/drivers/net/mdio/mdio-mux.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux.c`
Purpose: Core MDIO mux framework that creates child `mii_bus` instances and serializes parent-bus access through a switch callback.

Important symbols/config: `mdio_mux_parent_bus`, `mdio_mux_child_bus`, read/write trampolines for clause 22 and clause 45, `mdio_mux_init()`, and `mdio_mux_uninit()`. Parent bus locking is done via `parent_bus->mdio_lock` with nested lock class `MDIO_MUTEX_MUX`.

Dependencies/integration: Consumed by all `mdio-mux-*` frontends. It can either find a parent bus via `mdio-parent-bus` phandle or use a provided parent `mii_bus`.

Risks: Child bus list cleanup unregisters/frees all children but does not individually deallocate wrapper structs beyond devm lifetime. Probe-defer handling is selective: a deferred child registration aborts the whole mux. Study notes: this file defines the actual bus-switch serialization contract.

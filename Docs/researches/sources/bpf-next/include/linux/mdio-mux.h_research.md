# Research: sources/bpf-next/include/linux/mdio-mux.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdio-mux.h`
Declares the MDIO bus multiplexer framework. The core API is `mdio_mux_init()` with a `switch_fn(cur, desired, data)` callback and opaque `mux_handle`, plus `mdio_mux_uninit()`.
Dependencies are `device.h` and `phy.h`. Integration role is simple but important: it lets a parent MDIO bus expose child buses behind a selector; risk is mostly in caller-provided switching logic and ensuring the correct parent bus/device-tree relationship.

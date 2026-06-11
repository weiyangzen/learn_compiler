# Research: sources/bpf-next/drivers/net/wwan/wwan_hwsim.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/wwan_hwsim.c`
- Purpose: WWAN framework simulator for testing. Creates simulated WWAN devices with debugfs-driven create/destroy controls, dummy packet-data netdev support, AT command emulation, and optional NMEA/GNSS emulation.
- Important symbols: module param `devices`; `struct wwan_hwsim_dev` / `struct wwan_hwsim_port`; `wwan_hwsim_wwan_rtnl_ops`; AT parser `wwan_hwsim_at_emul_tx()`; NMEA timer path; debugfs create/destroy handlers and workqueue-based deletion.
- Dependencies/integration: Exercises WWAN core APIs (`wwan_register_ops`, `wwan_create_port`, `wwan_remove_port`) and optional GNSS integration. Uses its own device class plus top-level debugfs tree.
- Risks: Debugfs deletion is deferred to a workqueue specifically to avoid deadlocks with `debugfs_remove()`. Initial population loops can fail partway through and return early, leaving already-created simulated devices intact until module cleanup.
- Study notes: Useful as a reference backend for WWAN port semantics, especially AT echo/OK behavior and GNSS port handling.

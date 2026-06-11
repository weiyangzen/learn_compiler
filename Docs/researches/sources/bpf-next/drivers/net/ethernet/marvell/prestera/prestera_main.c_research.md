# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_main.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_main.c`
- Purpose: main switch driver orchestration: switch init/fini, netdevice creation/destruction, per-port open/close/MAC/MTU/stats operations, phylink/SFP binding, event handling, LAG management, flood domain/MDB helpers, and module init.
- Important symbols/config: workqueues `prestera_wq`/`prestera_owq`; netdevice ops `prestera_netdev_ops`; periodic stats refresh via `PRESTERA_STATS_DELAY_MS`; switch init stack wires router, switchdev, RX/TX, event handlers, counters, ACL, SPAN, devlink traps, LAGs, then ports.
- Dependencies: depends broadly on hardware API plus router/ACL/span/rxtx/devlink/ethtool/counter/switchdev modules, Linux notifier/phylink/of APIs, and netdevice core.
- Integration role: this is the top-level driver runtime above the PCI transport. `prestera_device_register()` allocates a devlink-backed switch object, initializes all subsystems, then exposes per-port netdevices. `prestera_device_unregister()` unwinds the full stack.
- Risks: error unwinding is long and order-sensitive; port creation uses `port->caps.transceiver` before `prestera_hw_port_cap_get()` populates `caps`, which is a visible initialization-order hazard; LAG create path appears to set `lag->dev` but not `lag->lag_id` there, relying on prior initialization in `prestera_lag_init()`; several phylink callbacks are stubs.
- Study notes: link state is cached in `port->state_mac` and refreshed from firmware port events, not by synchronous reads alone. SFP ports use phylink PCS callbacks; integral PHY ports program Prestera PHY mode directly. The port MAC validity rule requires the first five bytes to match the switch base MAC.

# Research: sources/bpf-next/drivers/input/gameport/gameport.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/gameport/gameport.c`
- Purpose: generic gameport bus/core: registration, asynchronous event processing, driver binding, sysfs control, polling, and speed measurement.
- Important symbols: global `gameport_mutex`, `gameport_list`, async queue `gameport_event_list`, port lifecycle helpers (`gameport_init_port`, `gameport_add_port`, `gameport_destroy_port`), bind/rebind/disconnect helpers, exported polling/open/close/registration APIs.
- Dependencies: device core/bus model, workqueues, timers, architecture-specific timing helpers, `CONFIG_HAS_IOPORT` defaults.
- Integration role: hardware drivers register `struct gameport`; protocol drivers register `struct gameport_driver`; this file mediates matching, child ports, sysfs `drvctl`, and periodic poll callbacks.
- Risks/study notes: registration is intentionally asynchronous through `system_long_wq`; duplicate event suppression and pending-child cleanup are subtle; `gameport_bus_match()` only checks `drv->ignore`, so actual probing policy lives in connect logic; study event queueing plus `gameport_disconnect_port()` together.

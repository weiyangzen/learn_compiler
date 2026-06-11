# Research: sources/bpf-next/drivers/rpmsg/rpmsg_core.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_core.c`
- Purpose: RPMsg bus/core implementation plus exported wrapper APIs.
- Important symbols: `rpmsg_class`, `rpmsg_bus`, `rpmsg_register_device{,_override}()`, `rpmsg_unregister_device()`, and the thin wrappers around backend endpoint/channel ops (`rpmsg_send*`, `rpmsg_create_ept`, `rpmsg_set_flow_control`, `rpmsg_get_mtu`, etc.).
- Core logic: device matching is by service name or OF match, with `driver_override` support. `rpmsg_dev_probe()` optionally auto-creates a default endpoint when the driver provides a callback, updates `rpdev->src` to the assigned endpoint address, runs driver probe, then optionally announces channel creation. Remove reverses announce/remove/endpoint teardown.
- Dependencies/integration: all backends implement the ops defined in `rpmsg_internal.h`; all RPMsg clients/drivers bind through this bus. Sysfs attributes (`name`, `src`, `dst`, `announce`, `driver_override`, `modalias`) live here.
- Risks: pseudo-devices registered with `driver_override` intentionally overwrite `rpdev->id.name` in `rpmsg_register_device_override()`, which matters for control/name-service binding. Wrappers return mixed error conventions depending on op presence (`-ENXIO`, `-EOPNOTSUPP`, or 0).
- Study notes: this file defines the bus contract; transport files mostly provide the ops tables that feed it.

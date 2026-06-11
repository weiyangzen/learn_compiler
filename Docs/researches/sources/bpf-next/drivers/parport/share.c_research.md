# Research: sources/bpf-next/drivers/parport/share.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/parport/share.c`
- Purpose: parallel-port core resource manager. It owns port/driver/device registration on a custom `parport` bus, reference counting, port discovery, and cooperative claiming/releasing of shared parallel ports.
- Important symbols: `parport_bus_type`, `parport_register_port()`, `parport_announce_port()`, `parport_remove_port()`, `__parport_register_driver()`, `parport_register_dev_model()`, `parport_claim()`, `parport_claim_or_block()`, `parport_release()`, and the fallback `dead_ops` used after a port is removed.
- Dependencies/integration: tied to Linux device model (`device_register()`, `driver_register()`, bus iteration), proc helpers (`parport_proc_*`), optional IEEE1284 daisy-chain support, module autoload via `request_module("parport_lowlevel")`, and low-level port ops supplied by hardware drivers.
- Risks/study notes: concurrency is central (`registration_lock`, multiple spinlocks, `cad_lock`); comments explicitly admit missing locking in `parport_release()` wait-list scans, so wakeup/claim paths deserve scrutiny. Lifetime rules are subtle: ports and devices rely on `device` refcounts plus module refs on `port->ops->owner`.

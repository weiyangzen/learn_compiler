# Research: sources/bpf-next/drivers/platform/surface/aggregator/controller.c

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/controller.c`
- Purpose: main SSAM controller implementation covering request ID generation, event completion, notifier/event registry, power-state notifications, wake IRQ handling, controller lifecycle, and synchronous request submission.
- Important subsystems: safe counters (`ssh_seq_*`, `ssh_rqid_*`), notifier chains with SRCU and RB-tree refcounting, event completion queues/workqueues, controller lifecycle (`ssam_controller_init/start/shutdown/destroy`), and synchronous request helpers (`ssam_request_*`, `ssam_request_do_sync*`).
- Dependencies: ACPI/serdev/gpio/IRQ/workqueue infrastructure; local request transport (`ssh_request_layer.h`), message builder usage via callers, and public SSAM controller API types.
- Integration role: this is the subsystem core logic that `core.c` wires to a `serdev_device`; bus/device drivers and higher clients rely on its exported APIs for requests, notifications, suspend/resume coordination, and firmware capability discovery.
- Risks: complex lifetime/concurrency model spanning rwsem state locks, SRCU notifier lists, workqueues, and transport shutdown; comments explicitly note unimplemented wake-event release logic and partial flush semantics.
- Power-management details: capability discovery is ACPI `_DSM`-driven when available, with DT defaults otherwise; display/D0 entry-exit notifications are wrapped as SAM requests and reused across suspend/hibernate/shutdown paths.
- Study notes: event enabling/disabling is reference-counted by `(registry,id)` key, not merely by notifier presence; observers bypass EC enable/disable. The cached `ssam_event_item` slab is a performance choice for small event payloads.

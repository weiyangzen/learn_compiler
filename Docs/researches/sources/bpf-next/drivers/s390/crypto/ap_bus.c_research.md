# Research: sources/bpf-next/drivers/s390/crypto/ap_bus.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/ap_bus.c`
- Purpose: core AP bus implementation: bus registration, AP configuration discovery, queue/card enumeration, interrupt/poll machinery, sysfs policy masks, binding completion tracking, and runtime rescans.
- Important symbols: globals `ap_perms`, `ap_queues`, `ap_qci_info`, `ap_scan_bus_*`; APIs such as `ap_wait`, `ap_get_qdev`, `ap_bus_force_rescan`, `ap_parse_mask_str`, `ap_wait_apqn_bindings_complete`; internal scan path `ap_scan_bus -> ap_scan_adapter -> ap_scan_domains`.
- Dependencies: heavy use of s390 AP instructions/facilities (`PQAP`, TAPQ, QCI, QACT), bus/device core, notifier/workqueue/timer/kthread infrastructure, mempool, sysfs, and debugfs-like s390 debug hooks.
- Integration role: central control plane for all AP crypto devices and drivers. Card/queue objects created here are later bound by AP drivers such as zcrypt or pkey-related consumers.
- Risks: large concurrency surface across scan mutexes, hash-table locks, poll/interrupt paths, sysfs mask changes, and driver override semantics; configuration changes can trigger reprobes/unbinds; bitmap parsing and reservation logic directly affect device ownership.
- Study notes: the most important concepts are APQN discovery, reservation masks (`apm`/`aqm`), and the dual interrupt/poll completion model. This file is the subsystem backbone.

# Research: sources/bpf-next/drivers/block/xen-blkback/xenbus.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/xen-blkback/xenbus.c`
Purpose: Xen blkback xenbus-side backend lifecycle for a virtual block device: probe/remove, xenstore negotiation, ring setup/teardown, sysfs stats, and block-device exposure. Important symbols: `backend_info`, `xen_blkif_alloc()/free()/disconnect()`, `connect_ring()`, `read_per_ring_refs()`, `backend_changed()`, `frontend_changed()`, `connect()`, plus module params `feature_persistent` and `buffer_squeeze_duration_ms`. Dependencies/integration: heavy use of Xenbus, grant table/event-channel APIs, kernel kthreads, block-device helpers (`bdev_file_open_by_dev`, cache/discard capability queries), and internal blkback types from `common.h`; it bridges hotplug/xenstore state into live backend worker threads (`xen_blkif_schedule`) per ring.

Risks/study notes: state handling is subtle because frontend/backend watches can race; `xen_update_blkif_status()` only connects once ring IRQs and `vbd.bdev_file` are ready. Ring setup validates protocol, queue count, ring-page-order, and allocates per-request metadata before mapping grants; disconnect must unwind partially initialized rings and returns `-EBUSY` when I/O is still inflight. Pay attention to persistent grant cleanup invariants (`BUG_ON` checks), deferred freeing via workqueue/module refcounting, and the xenstore ABI fields written/read (`feature-*`, `ring-ref*`, `event-channel`, `multi-queue-*`, `sector-size`, `physical-sector-size`).

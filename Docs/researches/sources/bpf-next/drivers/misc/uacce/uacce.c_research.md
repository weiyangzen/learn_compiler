# Research: sources/bpf-next/drivers/misc/uacce/uacce.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/uacce/uacce.c`
- Purpose: core character-device framework for exposing accelerator queues to userspace, including queue allocation, SVA binding, mmap, ioctl, poll, and device sysfs.
- Important symbols: global device namespace `uacce_xa`; per-device object `struct uacce_device`; per-open queue `struct uacce_queue`; fops `uacce_fops`; exported lifecycle APIs `uacce_alloc()`, `uacce_register()`, `uacce_remove()`.
- Core flow: parent accelerator drivers allocate/register a `uacce_device`. Userspace `open()` allocates a queue, optionally binds IOMMU SVA/PASID, calls device `get_queue()`, and tracks it on `uacce->queues`. `ioctl()` starts/stops queues or passes through to device ops; `mmap()` exposes defined queue file regions; `poll()` delegates readiness to `is_q_updated()`.
- Dependencies: char-dev core, IOMMU SVA APIs, XArray, waitqueues, VM operations, and external accelerator-specific `uacce->ops`.
- Integration role: common userspace ABI layer for accelerator drivers, plus sysfs attributes for API version, flags, algorithms, available instances, queue region sizes, and optional isolation controls.
- Risks: correctness heavily depends on driver-provided ops respecting the locking contract. `uacce_remove()` nulls `ops`/`parent` after cdev removal to avoid UAF, so callers must tolerate queues becoming invalid asynchronously. `mmap()` only allows `MMIO` and `DUS` region types in visible code.
- Study notes: the main study path is lifecycle ordering: `uacce_alloc` -> `uacce_register` -> user `open/ioctl/mmap/poll` -> `uacce_remove`. Also note the explicit lock-order commentary around `mmap_lock`, `uacce->mutex`, and `q->mutex`.

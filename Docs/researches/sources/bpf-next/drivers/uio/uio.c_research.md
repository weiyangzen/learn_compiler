# Research: sources/bpf-next/drivers/uio/uio.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio.c`
- Purpose: UIO core implementation providing device registration, sysfs layout, interrupt/event delivery, char-device I/O, and mmap support for exported memory/port regions.
- Important symbols/config: `struct uio_device`, per-map/per-port sysfs wrappers, `__uio_register_device()`, `uio_unregister_device()`, `uio_event_notify()`, and file ops `uio_fops`.
- Dependencies: class/cdev/idr infrastructure, sysfs/kobject APIs, threaded IRQs, wait queues, fasync, DMA mapping, and `struct uio_info` callbacks from device drivers.
- Integration role: every UIO driver in this subtree ultimately registers a `uio_info` with this core; userspace sees `/dev/uioX` plus sysfs `maps/` and `portio/` metadata.
- Risks: careful lifetime handling is essential because devices can be unregistered while FDs remain open; mmap behavior depends on `memtype`; DMA-coherent mapping is explicitly discouraged; open/read/write paths rely on driver-provided callbacks being safe under `info_lock`.
- Study notes: follow `__uio_register_device()`, `uio_open()/read()/write()/mmap()`, and `uio_dev_add_attributes()` to understand the UIO ABI exposed to userspace.

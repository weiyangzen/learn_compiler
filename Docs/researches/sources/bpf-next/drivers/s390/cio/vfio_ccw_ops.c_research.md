# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_ops.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_ops.c`
- Purpose: implements VFIO mediated-device operations: init/release, open/close, read/write of regions, ioctls, IRQ wiring, device reset, and DMA invalidation callbacks.
- Important symbols: `vfio_ccw_dev_ops`, `vfio_ccw_mdev_probe/remove`, `vfio_ccw_mdev_open_device`, `vfio_ccw_mdev_ioctl`, `vfio_ccw_register_dev_region`; `vfio_ccw_dma_unmap` forces a reset when pinned IOVA ranges are invalidated.
- Dependencies: VFIO core/device helpers, eventfd, nospec helpers for region indexing, `vfio_ccw_private`, and region registration helpers implemented elsewhere.
- Integration role: this is the userspace ABI surface for the mediated CCW device. Writes to the config region dispatch FSM I/O requests; IRQ/eventfd setup exposes I/O, CRW, and device-request channels.
- Risks: `mutex_trylock` on config-region writes returns `-EAGAIN`, so userspace must handle transient contention; reset on DMA unmap is coarse but required by “drivers MUST unpin pages” semantics; dynamic region array uses `krealloc`, so region registration order matters.
- Study notes: follow this file alongside `linux/vfio_ccw.h`; it encodes how the internal driver maps onto the VFIO device model.

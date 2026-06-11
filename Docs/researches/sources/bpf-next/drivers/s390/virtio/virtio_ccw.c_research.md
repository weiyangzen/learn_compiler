# Research: sources/bpf-next/drivers/s390/virtio/virtio_ccw.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/virtio/virtio_ccw.c`
- Purpose: ccw transport implementation for virtio on s390, covering virtqueue setup/teardown, feature negotiation, config/status I/O, interrupt handling, device online/offline lifecycle, and optional adapter-interrupt acceleration.
- Important symbols/configuration: `struct virtio_ccw_device`, `struct virtio_ccw_vq_info`, `struct vcdev_dma_area`, command opcodes like `CCW_CMD_SET_VQ`/`READ_FEAT`/`SET_VIRTIO_REV`, activity flags `VIRTIO_CCW_DOING_*`, revision cap `VIRTIO_CCW_REV_MAX`, module param `no_auto`, and global `virtio_ccw_use_airq`.
- Core subsystems: `ccw_io_helper()` serializes channel I/O and waits on `wait_q`; queue discovery goes through `virtio_ccw_find_vqs()` and `virtio_ccw_setup_vq()`; thin interrupts use `airq_info`, `airq_iv_*`, and summary indicators; classic notifications scan `indicators()` bits in the interrupt handler.
- Dependencies: ccw device APIs, DMA helpers, KVM hypercall notification path, vring/virtio core, s390 airq/tpi/cio infrastructure, and device-tree-free ccw probing via `struct ccw_driver`.
- Integration role: low-level transport that exposes a `virtio_device` to generic virtio drivers while translating operations into ccw channel programs and s390 interrupt models.
- Risks: substantial state-machine complexity around `curr_io`, `err`, hot-unplug/offline, and interrupt races; indicator registration/deregistration must match transport mode; legacy and revisioned queue formats diverge; `virtio_ccw_get_config()`/`set_config()` transfer only `offset + len`, so cache coherency of `vcdev->config` matters.
- Study notes: `virtio_ccw_set_transport_rev()` actively negotiates down from rev 2 to legacy mode on `-EOPNOTSUPP`; `find_vqs()` supports sparse `vqs_info` entries by compressing actual queue indices.

# Research: sources/bpf-next/arch/um/drivers/virtio_uml.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/virtio_uml.c`
- Purpose: main UML vhost-user virtio transport driver. It connects to a Unix socket, negotiates vhost-user features/protocol features, exposes a `virtio_device`, manages vrings/FDs, and handles slave requests, config access, suspend/resume, and command-line device instantiation.
- Important symbols: `struct virtio_uml_device`, `vhost_user_send()/recv_*()`, `vhost_user_set_mem_table()`, `vu_setup_vq()`, `vu_find_vqs()`, `virtio_uml_config_ops`, command-line parsers, and platform driver probe/remove.
- Dependencies/integration: uses `vhost_user.h`, UML physical memory layout (`uml_reserved`, `physmem_size`, `phys_mapping()`), time-travel hooks, IRQ plumbing, and Linux virtio/platform/OF infrastructure.
- Risks/study notes: advertised shared memory intentionally excludes the binary-backed reserved prefix, so DMA into globals/hidden regions is not representable; request/ACK logic depends on protocol feature negotiation; suspend behavior is split between `no_vq_suspend`, wakeup capability, and time-travel-aware IRQ delivery.

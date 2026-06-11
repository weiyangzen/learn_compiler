# Research: sources/bpf-next/drivers/rpmsg/virtio_rpmsg_bus.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/virtio_rpmsg_bus.c`
- Purpose: virtio transport backend for RPMsg, including endpoint registry, buffer management, channel creation, name service, and control pseudo-device support.
- Important symbols: `virtproc_info` owns the virtio device, RX/TX virtqueues, coherent buffer pool, endpoint IDR, TX lock, and send waitqueue. `rpmsg_hdr` is the wire header. `virtio_rpmsg_channel` wraps `rpmsg_device` with a `virtproc_info` backpointer.
- Core logic: `__rpmsg_create_ept()` allocates endpoints and assigns local addresses via IDR, reserving addresses below 1024. `__rpmsg_create_channel()` de-duplicates `(name,src,dst)` tuples and registers new `rpmsg_device`s. `rpmsg_send_offchannel_raw()` uses fixed-size 512-byte buffers, optionally blocks up to 15 seconds for TX space, fills the header, and submits the outbuf. RX completion looks up the destination endpoint, kref-protects it, invokes the callback under `cb_lock`, and recycles the receive buffer.
- Dependencies/integration: depends on virtio, DMA-coherent memory, RPMsg core, and optionally name-service support via `VIRTIO_RPMSG_F_NS`. Probe always adds a control pseudo-device and conditionally adds a name-service pseudo-device.
- Risks: TX buffer management is intentionally simplistic; if `virtqueue_add_outbuf()` fails after a buffer is acquired, the comment notes that the buffer is effectively lost for future TX reuse. MTU is rigidly capped by the fixed 512-byte buffer size. No flow-control endpoint op is implemented, so generic flow-control ioctls are unsupported on this transport.
- Study notes: this is the most complete RPMsg backend in the subset and a good reference for how the core hooks are expected to behave.

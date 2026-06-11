# Research: sources/bpf-next/drivers/virtio/virtio_input.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio_input.c`
- Purpose: virtio input frontend mapping virtio input config/virtqueues to the Linux input subsystem.
- Important symbols: `struct virtio_input`, event/status queue handlers `virtinput_recv_events` / `virtinput_recv_status`, config readers `virtinput_cfg_select/bits/abs`, lifecycle functions `virtinput_probe/remove/freeze/restore`.
- Dependencies: virtio core, input core/MT support, virtio input UAPI structs, DMA-aware queue helper `virtqueue_add_inbuf_cache_clean`.
- Integration role: discovers device capabilities from virtio config space, configures an `input_dev`, feeds guest input events from the event virtqueue, and sends status/LED feedback back through the status virtqueue.
- Risks: status updates are best-effort and silently dropped on allocation/queueing failures; driver requires `VIRTIO_F_VERSION_1`; the EV_MSC timestamp suppression for multitouch is a targeted workaround for feedback amplification and is easy to miss when debugging timestamp behavior.
- Study notes: config-space bitmaps are byte streams, not native bitmaps; the driver only allocates as many preposted event buffers as fit in both vring and local `evts[64]`; `ready` is protected by a spinlock to gate queue callbacks during teardown and PM transitions.

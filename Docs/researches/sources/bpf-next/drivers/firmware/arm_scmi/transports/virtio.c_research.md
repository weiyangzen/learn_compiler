# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/virtio.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/virtio.c`
- Purpose: VirtIO SCMI transport with one TX virtqueue and optional RX virtqueue, supporting polling, IRQ completion, deferred processing of prefetched replies, and per-message lifetime tracking.
- Important symbols: `struct scmi_vio_channel`, `struct scmi_vio_msg`, poll-state enum, `scmi_vio_complete_cb()`, `scmi_vio_deferred_tx_worker()`, `virtio_send_message()`, `virtio_mark_txdone()`, `virtio_poll_done()`, and `scmi_virtio_desc`.
- Dependencies/integration/risk/study notes: depends on virtio core, `virtio_scmi` UAPI, core msg transport helpers, and a global single `scmi_vdev`. This is the most concurrency-heavy transport here: refcounts protect channels/messages against races between polling and IRQ paths, and timed-out polled messages are intentionally not force-freed until the host returns buffers. Study this file if transport correctness under late replies matters.

# Research: sources/bpf-next/drivers/virtio/virtio_ring.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_ring.c`
Purpose: core virtqueue/vring implementation shared by virtio transports. It owns queue allocation, DMA mapping, split vs packed ring operations, notification suppression, buffer add/get paths, resize/reset, interrupt dispatch, and exported helpers used by other drivers.

Important symbols/configuration: `struct vring_virtqueue` is the central runtime object; `enum vq_layout` selects split/packed and `IN_ORDER` variants; `struct virtqueue_ops` abstracts per-layout operations; `vring_use_map_api()` gates DMA API vs direct physical addressing; `CONFIG_VIRTIO_HARDEN_NOTIFICATION`, `DEBUG`, `VIRTIO_RING_F_INDIRECT_DESC`, `VIRTIO_RING_F_EVENT_IDX`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_IN_ORDER`, and `VIRTIO_F_ORDER_PLATFORM` materially change behavior.

Dependencies: Linux virtio core APIs, DMA mapping APIs, scatterlists, memory barriers (`virtio_mb/wmb/rmb`), Xen quirk detection, KMSAN hooks, and device-specific `virtio_config_ops` callbacks such as queue reset/enable. Exported APIs include `virtqueue_add_*`, `virtqueue_kick*`, `virtqueue_get_buf*`, `virtqueue_resize/reset`, DMA map helpers, and address queries.

Integration role: this file is the transport-neutral engine behind most virtio drivers. Higher-level drivers create queues via `vring_create_virtqueue[_map]`, feed SGs through `virtqueue_add_*`, consume completions via `virtqueue_get_buf*`, and receive callbacks through `vring_interrupt()`.

Risks: correctness depends on subtle descriptor bookkeeping and barrier placement; packed-ring wrap-counter logic is easy to regress; resize/reset paths rely on device support hooks and can leave queues degraded on partial failure; mixed DMA/no-DMA mode and indirect descriptors create multiple cleanup paths; bad peer behavior marks queues `broken` and can permanently stop progress.

Study notes: trace one lifecycle per layout: create -> `virtqueue_add_*` -> `virtqueue_kick_prepare/notify` -> interrupt -> `virtqueue_get_buf_ctx`; compare split free-list management (`free_head`, `desc_extra.next`) against packed descriptor-state tracking (`last`, `num`, wrap counters); exported DMA helpers are also part of the ABI surface for transports/drivers that pre-map buffers.

# Research: sources/bpf-next/drivers/virtio/virtio_vdpa.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_vdpa.c`
Purpose: adapts a `vdpa_device` into a Linux `virtio_device`, using vrings created by `virtio_ring.c` and vDPA config ops for queue/config control.

Important symbols/configuration: `struct virtio_vdpa_device` embeds `struct virtio_device`; `virtio_vdpa_setup_vq()` allocates/configures one queue, selects notification method (`kick_vq` vs `kick_vq_with_data`), maps ring memory, sets queue addresses/state, and marks readiness; `virtio_vdpa_config_ops` implements the virtio transport hooks for the synthetic device.

Dependencies: vDPA core APIs, virtio core, vring helpers, IRQ affinity helpers (`group_cpus_evenly`), and transport feature filtering via `vring_transport_features()`.

Integration role: this is the bridge layer allowing ordinary virtio drivers to bind atop vDPA-backed devices. Probe registers a synthetic virtio device with the vDPA bus as backend.

Risks: queue setup is feature-sensitive and partially stateful; `VIRTIO_F_NOTIFICATION_DATA` is cleared if backend lacks `kick_vq_with_data`; queue size/min/max handling depends on optional backend ops; error unwinding must deactivate queues and delete vrings in the correct order; affinity mask creation can fail separately from queue creation.

Study notes: follow the transport boundary carefully: virtio drivers see a normal `virtio_device`, while all hardware actions translate to `vdpa_config_ops`. `vdev->vmap` is populated from queue 0’s map for later DMA helper use.

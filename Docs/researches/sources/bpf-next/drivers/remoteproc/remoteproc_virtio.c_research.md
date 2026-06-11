# Research: sources/bpf-next/drivers/remoteproc/remoteproc_virtio.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_virtio.c`
- Bridges remoteproc firmware `RSC_VDEV` resources into Linux virtio devices and preallocated vrings backed by remoteproc carveouts.
- Important symbols: `rproc_vq_interrupt()`, `rp_find_vq()`, `rproc_virtio_find_vqs()`, `rproc_virtio_config_ops`, `rproc_add_virtio_dev()`, platform probe/remove for `"rproc-virtio"`.
- Dependencies: virtio core/ring APIs, DMA and reserved-memory plumbing, platform devices created by `remoteproc_core.c`, and carveout/notifyid management from core.
- Integration role: each `RSC_VDEV` causes creation of a child platform device; probe parses vrings, allocates notify IDs/carveouts, registers a subdevice, and later subdevice start registers the actual virtio device so rpmsg/virtio drivers can bind.
- Risks: design assumes preallocated vring memory and explicitly disables `VIRTIO_F_RING_PACKED`; config-space access is raw memcpy into the resource table and relies on correct bounds; device lifetime is layered across platform device, virtio device, and retained rproc reference, so remove ordering matters.
- Study notes: follow the data flow `RSC_VDEV -> platform_device("rproc-virtio") -> rproc_vdev -> virtio_device -> virtqueues`; this file is the key to understanding rpmsg bring-up.

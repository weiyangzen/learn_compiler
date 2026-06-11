# Research: sources/bpf-next/drivers/nvdimm/nd_virtio.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/nd_virtio.c`
- Purpose: virtio-pmem flush path implementation; translates `nd_region` flush requests into virtqueue requests and supports async flush via chained BIOs.
- Important symbols/config: `virtio_pmem_host_ack()`, `virtio_pmem_flush()`, `async_pmem_flush()`, `struct virtio_pmem_request`. Flush requests use `VIRTIO_PMEM_REQ_TYPE_FLUSH`.
- Dependencies/integration: tied to `virtio_pmem.h` state (`req_vq`, `req_list`, locks, waitqueues) and libnvdimm `nd_region->provider_data` carrying the `virtio_device`. `async_pmem_flush()` is used as region flush callback by `virtio_pmem.c`.
- Risks/study notes: queue-full handling uses a wait/list scheme under `pmem_lock`; correctness depends on host acks waking both the completed request and one deferred waiter. `virtqueue_kick()` failure and device reset state both collapse to `-EIO`.

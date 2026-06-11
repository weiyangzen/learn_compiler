# Research: sources/bpf-next/drivers/nvdimm/virtio_pmem.h

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/virtio_pmem.h`
- Purpose: private interface for the virtio pmem driver pair.
- Important symbols/config: `struct virtio_pmem_request` (request/response plus waitqueues and deferral list node) and `struct virtio_pmem` (virtqueue, flush mutex, nvdimm bus descriptor, request list, spinlock, range info).
- Dependencies/integration: shared by `virtio_pmem.c` and `nd_virtio.c`; declares `virtio_pmem_host_ack()` and `async_pmem_flush()`.
- Risks/study notes: the split between `flush_lock` and `pmem_lock` is deliberate: one serializes guest flush semantics, the other protects virtqueue/request-list state.

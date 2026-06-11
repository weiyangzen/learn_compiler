# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/queue/interface/ia_css_queue.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/queue/interface/ia_css_queue.h`
- Public generic queue API supporting local circular-buffer queues and remote queues backed by SP/host memory.
- Main operations: local/remote init, uninit, enqueue/dequeue, empty/full checks, used/free space, peek, and size query. It exposes `ia_css_queue_t` as the handle type and `ia_css_queue_local_t` as the local descriptor.
- Integration note: remote queue mechanics rely on `ia_css_queue_comm.h` plus low-level access helpers from `queue_access.h`.

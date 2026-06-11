# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.h`
- Purpose: central private header for virtio-gpu, defining nearly all internal driver state and cross-file APIs.
- Important symbols: object/resource structs, fence structs, `virtio_gpu_output`, framebuffer/plane private states, virtqueue wrapper, capability-cache types, `struct virtio_gpu_device`, and `struct virtio_gpu_fpriv`.
- Dependencies/integration: all major subsystems share this header; it encodes the internal ABI between KMS, GEM, virtqueue, fencing, prime, and submit code.
- Risks/study notes: many fields are concurrency-sensitive (`display_info_lock`, `resource_export_lock`, `host_visible_lock`, work items, waitqueues). This is the best map of subsystem boundaries.

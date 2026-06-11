# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_object.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_object.c`
- Purpose: low-level object lifetime management, resource ID allocation, GEM object creation, shmem-to-virtio attachment, and host resource destruction.
- Important symbols: `virtio_gpu_resource_id_get()/put()`, `virtio_gpu_cleanup_object()`, `virtio_gpu_detach_object_fenced()`, `virtio_gpu_create_object()`, `virtio_gpu_object_create()`.
- Dependencies/integration: combines DRM shmem objects with virtio resource creation/attach commands; optional virglrenderer workaround avoids resource ID reuse by using a global monotonic sequence instead of an IDA.
- Risks/study notes: cleanup for created objects is asynchronous because resource unref completion owns final free. Imported/VRAM objects have separate destroy paths and lock requirements.

# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_ioctl.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_ioctl.c`
- Purpose: implements userspace ioctls for mapping, feature queries, resource creation/info, data transfer, waits, caps, blob creation, and context initialization.
- Important symbols: `virtio_gpu_getparam_ioctl()`, `virtio_gpu_resource_create_ioctl()`, `virtio_gpu_transfer_*_ioctl()`, `virtio_gpu_wait_ioctl()`, `virtio_gpu_get_caps_ioctl()`, `virtio_gpu_resource_create_blob_ioctl()`, `virtio_gpu_context_init_ioctl()`, and `virtio_gpu_ioctls[]`.
- Dependencies/integration: heavily uses `virtio_gpu_fpriv`, object arrays, private fences, capability cache, and virgl context creation; many ioctls conditionally require `has_virgl_3d`, `has_resource_blob`, or `has_context_init`.
- Risks/study notes: blob validation is strict on memory type, UUID capability, and dword alignment of host3D command streams. `getparam` copies `int` values to a user `u64` pointer, which is intentional ABI behavior but worth remembering.

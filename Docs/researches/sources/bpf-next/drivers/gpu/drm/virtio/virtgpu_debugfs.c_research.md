# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_debugfs.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_debugfs.c`
- Purpose: debugfs reporting for feature flags, fence progress, and host-visible memory allocator state.
- Important symbols: `virtio_gpu_features()`, `virtio_gpu_debugfs_irq_info()`, `virtio_gpu_debugfs_host_visible_mm()`, and `virtio_gpu_debugfs_init()`.
- Dependencies/integration: reads `struct virtio_gpu_device` feature booleans and `drm_mm`, and registers files through DRM debugfs.
- Risks/study notes: purely observational, but useful for validating negotiated features and fence advancement.

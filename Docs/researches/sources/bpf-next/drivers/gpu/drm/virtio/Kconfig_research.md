# Research: sources/bpf-next/drivers/gpu/drm/virtio/Kconfig

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/Kconfig`
- Purpose: build configuration for the virtio GPU DRM driver and its optional KMS support.
- Important configuration: `CONFIG_DRM_VIRTIO_GPU` depends on `DRM && VIRTIO_MENU && MMU`, selects GEM shmem, KMS helper, client selection, and shared-buffer support; `CONFIG_DRM_VIRTIO_GPU_KMS` gates modesetting and defaults to `y`.
- Integration role: separates render-only/headless deployments from scanout support.
- Risks/study notes: code in `virtgpu_kms.c` dynamically masks `DRIVER_MODESET/DRIVER_ATOMIC` when KMS is disabled.

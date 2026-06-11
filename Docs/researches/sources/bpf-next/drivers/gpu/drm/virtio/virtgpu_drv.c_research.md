# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.c`
- Purpose: top-level virtio driver registration, probe/remove/shutdown, module parameter handling, and final `drm_driver` definition.
- Important symbols: module param `virtio_gpu_modeset`, `virtio_gpu_probe()`, `virtio_gpu_remove()`, `virtio_gpu_shutdown()`, `virtio_gpu_config_changed()`, `virtio_gpu_driver`, and final static `drm_driver driver`.
- Dependencies/integration: probe allocates DRM device on the parent device, applies PCI VGA aperture quirks when relevant, calls `virtio_gpu_init()`, registers DRM, and enables DRM client setup.
- Risks/study notes: firmware-only environments can suppress probe unless modeset is explicitly enabled; shutdown only unplugs DRM, while full teardown happens in remove.

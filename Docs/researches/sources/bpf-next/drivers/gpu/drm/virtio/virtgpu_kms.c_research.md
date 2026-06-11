# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_kms.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_kms.c`
- Purpose: common device initialization/teardown and virtqueue/KMS feature negotiation for virtio-gpu.
- Important symbols: `virtio_gpu_config_changed_work_func()`, `virtio_gpu_init_vq()`, `virtio_gpu_get_capsets()`, `virtio_gpu_init()`, `virtio_gpu_deinit()`, `virtio_gpu_release()`, `virtio_gpu_driver_open()/postclose()`.
- Dependencies/integration: negotiates virtio feature bits, sets up queues/work items/IDAs/waitqueues, initializes modeset through `virtio_gpu_modeset_init()`, fetches EDID/display info/capsets, and manages per-file virgl contexts.
- Risks/study notes: host-visible shared-memory support is optional and uses `drm_mm`; cleanup is split between `deinit()` and `release()`. KMS can be compiled in yet runtime-disabled by config or zero scanouts.

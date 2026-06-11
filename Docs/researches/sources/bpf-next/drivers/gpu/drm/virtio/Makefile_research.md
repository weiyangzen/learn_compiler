# Research: sources/bpf-next/drivers/gpu/drm/virtio/Makefile

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/Makefile`
- Purpose: object list for the virtio GPU driver.
- Important symbols: `virtio-gpu-y := ...` includes display, plane, GEM/object, fence, ioctl, prime, submit, trace, and queue logic.
- Integration role: indicates this subset covers most of the driver except some helper files not shown in prompt (`virtgpu_vq.c`, `virtgpu_vram.c`).
- Risks/study notes: ABI-sensitive command transport lives outside this subset, so this view is enough for interfaces and state flow, not full wire encoding.

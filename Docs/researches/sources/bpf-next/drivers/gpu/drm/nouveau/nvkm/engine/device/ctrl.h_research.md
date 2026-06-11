# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.h

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.h`
- Purpose: private header for the device control object.
- Important symbols/configuration: `nvkm_control(p)` container macro, `struct nvkm_control` embedding `struct nvkm_object` plus `struct nvkm_device *device`, and `extern const struct nvkm_device_oclass nvkm_control_oclass`.
- Dependencies/integration: bridges `ctrl.c` into the device/object framework.
- Risks/study notes: minimal header; most behavior lives in the method handlers in `ctrl.c`.

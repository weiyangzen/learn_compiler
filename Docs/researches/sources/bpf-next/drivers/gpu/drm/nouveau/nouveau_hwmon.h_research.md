# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.h`
Tiny header defining `struct nouveau_hwmon`, accessor `nouveau_hwmon()`, and init/fini prototypes. Integration role is just storing hwmon registration state under `nouveau_drm`.

Study note: include guard name is `__NOUVEAU_PM_H__`, which is slightly misleading for an hwmon header.

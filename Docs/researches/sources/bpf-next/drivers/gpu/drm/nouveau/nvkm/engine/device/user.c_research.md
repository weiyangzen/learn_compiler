# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/user.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/user.c`
Purpose: user-visible NVIF device object implementation for querying device info/time, mapping MMIO, reference-counted init/fini, and enumerating child classes. Important symbols: `struct nvkm_udevice`, `nvkm_udevice_info()`, `nvkm_udevice_time()`, `nvkm_udevice_map()`, `nvkm_udevice_child_get()`, `nvkm_udevice_sclass`. Dependencies/integration: consumes `nvkm_device`, `fb`, `instmem`, `timer`, and engine lookup APIs; maps BAR0 via `device->func->resource_addr/size`; advertises control/MMU/fault/VFN children after engine classes. Risks/study notes: info handling supports legacy v0 and newer v1 formats but only a small `NV_DEVICE_INFO_UNIT` subset; platform/family mapping is partly hardcoded by chipset/card_type and needs auditing when new GPU families land.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/driver.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/driver.h`
Backend-driver vtable for NVIF transport: init/suspend/resume/ioctl/map/unmap plus `nvif_driver_init()` and the exported `nvif_driver_nvkm`. It is the abstraction layer beneath `nvif_client/object`, and the main risks are backend contract mismatches, especially around mapping lifetime and the odd `void **hack` ioctl out-parameter.

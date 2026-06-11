# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/os.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/os.h`
Platform/OS shim header importing Linux kernel types/services and defining endian-correct `ioread/iowrite*_native` helpers plus a 64-bit write helper built from two 32-bit writes. It is foundational for the whole NVIF layer, and the main study point is that portability here means “across kernel/platform variants,” not userspace portability.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/object.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/object.h`
Core NVIF object abstraction with parent/client/name/handle/class/private pointer/MMIO map plus ctor/ioctl/method/map APIs and a large set of register read/write/mask and class-selection macros. It depends on `os.h` and `drf.h`, sits beneath nearly every other NVIF wrapper, and is high-risk because it centralizes lifecycle, MMIO access, and heavy macro metaprogramming.

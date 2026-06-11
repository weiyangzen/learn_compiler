# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ioctl.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ioctl.h`
Defines the NVIF transport ioctl envelope and submessage structs for class enumeration, object creation/deletion, methods, and mapping/unmapping, using `struct_group_tagged` plus static assertions to freeze header layout. It is the core wire protocol between NVIF clients and drivers, and the main risk is ABI breakage or mis-sized flexible-array payloads.

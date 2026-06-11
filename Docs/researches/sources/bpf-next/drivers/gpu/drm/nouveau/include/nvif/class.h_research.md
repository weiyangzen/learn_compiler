# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/class.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/class.h`
Master catalog of NVIF class IDs, mixing internal synthetic negative classes with NVIDIA-assigned hardware/software classes for device, memory, VMM, channels, display blocks, engines, codecs, and compute generations up through Blackwell. It is foundational for object creation and class negotiation across the NVIF stack; the main risk is choosing a class unsupported by a device or pairing it with the wrong interface struct version.

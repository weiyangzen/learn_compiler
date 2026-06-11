# Research: sources/bpf-next/include/uapi/linux/agpgart.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/agpgart.h`
- Purpose: userspace ioctl ABI for the legacy AGP GART subsystem.
- Important symbols/configuration: ioctl set `AGPIOC_*`; userspace-visible structs `agp_info`, `agp_setup`, `agp_segment`, `agp_region`, `agp_allocate`, `agp_bind`, `agp_unbind`; `AGP_DEVICE` path.
- Dependencies/integration: conditionally hides most definitions from kernel builds; relies on kernel scalar typedefs like `__kernel_size_t`/`__kernel_off_t`.
- Risks: only defined outside `__KERNEL__`, so dual-use code must account for that; pointer-bearing structs (`seg_list`) cross the ioctl boundary; legacy interface with platform-specific semantics.
- Study notes: this is an old character-device control plane, not part of modern DRM memory management.

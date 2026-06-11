# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.h

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.h`
Purpose: defines the packed CRAT/VCRAT wire format, subtype constants/flags, and the small public API for creating/parsing CRAT images and retrieving GPU cache info.

Important symbols/configuration:
- Packed ABI structs: `crat_header`, `crat_subtype_computeunit`, `memory`, `cache`, `tlb`, `ccompute`, `iolink`, `crat_subtype_generic`.
- Constants for subtype IDs, flag bitfields, interface types, reserved lengths, and fixed `CRAT_SIBLINGMAP_SIZE`.
- `COMPUTE_UNIT_CPU` / `COMPUTE_UNIT_GPU` flags drive virtual image creation.
- `struct kfd_gpu_cache_info` is the compact internal description consumed by topology-building code.

Dependencies:
- Only `linux/types.h` plus forward declaration of `struct kfd_node`; designed as a low-level format header.

Integration role:
- Acts as the ABI/layout contract between firmware-like CRAT blobs, KFD parsers/builders, and topology consumers.
- `#pragma pack(1)` and fixed-size arrays make layout stability explicit.

Risks:
- Layout is ABI-critical; comments explicitly warn not to change `CRAT_SIBLINGMAP_SIZE`.
- Packed structs can hide alignment pitfalls if directly dereferenced on architectures sensitive to unaligned access.
- Several reserved fields/length macros mean future extension must preserve existing binary layout.

Study notes:
- This file is best read alongside `kfd_crat.c`; the header gives the schema, the C file gives the population/parsing rules.
- The distinction between CRAT flags and KFD/HSA-derived capability flags matters when tracing topology translation.

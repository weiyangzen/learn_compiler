# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c`
- Purpose: HMM/SVM migration engine for moving pages between system RAM and GPU VRAM, including CPU-fault-driven migration back to RAM.
- Important symbols: `svm_migrate_copy_memory_gart`, `svm_migrate_vma_to_vram`, `svm_migrate_vma_to_ram`, `svm_migrate_vram_to_ram`, `svm_migrate_to_vram`, `svm_migrate_to_ram`, `kgd2kfd_init_zone_device`.
- Dependencies: tightly coupled to amdgpu VM/TTM/GART/job APIs, Linux `migrate_vma`, HMM `dev_pagemap`, KFD SVM range tracking, and SMI migration event hooks.
- Integration role: backs KFD shared virtual memory by allocating device-private/coherent page structs, copying data with SDMA/GART mappings, and updating process/range accounting.
- Risks: many partial-migration/error paths with mixed CPU/VRAM pages are easy to get wrong; migration is serialized on shared move entities and can become a bottleneck; CPU-fault path depends on `zone_device_data` and process/mm lifetimes remaining valid.
- Study notes: VRAM-to-VRAM migration is implemented as VRAM->RAM then RAM->VRAM fallback; `kgd2kfd_init_zone_device` only enables HMM on GFX9+ and disables support if `devm_memremap_pages` fails.

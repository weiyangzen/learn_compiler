# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.c`
Implements Nouveau TTM resource backing via NVIF memory objects and VMM mapping. `nouveau_mem_map()` selects per-VMM-class map arguments, `nouveau_mem_host()` allocates host/GART memory descriptors from TTM pages or SG tables, `nouveau_mem_vram()` allocates VRAM memory objects, and `nouveau_mem_del/fini()` clean up NVIF resources and VMAs.

Dependencies are TTM, NVIF MMU/VMM/MEM classes, and Nouveau MMU type selection from `drm->ttm`. Integration role: this is a low-level memory-object adapter between TTM placement/resource management and the GPU-visible NVIF memory model.

Risks/study notes: host allocation logic conditionally strips `kind`/`comp` depending on MMU capabilities, including remapping `kind` on GF100+ when compression is unsupported. The code assumes MMU class-specific ctor argument formats; unsupported class cases `WARN_ON(1)` and return `-ENOSYS`, so bring-up on new MMU classes needs updates here.

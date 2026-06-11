# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.h`
Purpose/role: private VMM type system and backend contract. Important symbols: `struct nvkm_vmm_pt`, `union nvkm_pte_tracker`, `struct nvkm_vmm_desc_func`, `struct nvkm_vmm_desc`, `struct nvkm_vmm_page`, `struct nvkm_vmm_func`, PFN bit macros, helper prototypes, and debug/map-iteration macros. Dependencies: `priv.h`, `core/memory.h`. Risks/study notes: this header defines the ABI between `vmm.c` and all hardware-specific `vmm*.c` backends; dual-PT (`SPT/LPT`) semantics and PFN helpers are especially important for later generations.

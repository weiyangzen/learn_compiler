# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.c`
Purpose/role: generic virtual memory manager core: page-table tree allocation/refcounting, sparse handling, mapping/unmapping, PFN mapping, VMA split/merge/free-tree management, bootstrap, and lifetime control. Important symbols: `nvkm_vmm_iter()` depth-first PT walker, PT helpers (`nvkm_vmm_pt_new/del`, ref/unref helpers), VMA helpers (`nvkm_vma_new/tail`, node search/split/merge), high-level APIs (`nvkm_vmm_get/put/map/unmap/pfn_map/pfn_unmap/raw_*`, `nvkm_vmm_boot`, `nvkm_vmm_new`). Dependencies: `vmm.h`, `subdev/fb.h`, MMU PT cache APIs, many backend `desc->func` callbacks. Risks/study notes: this is the most complex file in the subset; correctness depends on refcount symmetry, sparse/LPT-SPT interactions, managed-range rules, and synchronized use of `mutex.vmm/ref/map`.

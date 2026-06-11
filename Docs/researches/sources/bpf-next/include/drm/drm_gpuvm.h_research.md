# Research: sources/bpf-next/include/drm/drm_gpuvm.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_gpuvm.h`
- Purpose: generic DRM GPU virtual address manager. It tracks GPU mappings (`struct drm_gpuva`) inside a VM (`struct drm_gpuvm`), plus per-object indirection/caching through `struct drm_gpuvm_bo`.
- Important symbols: map storage uses an RB/interval-tree hybrid plus list links in `drm_gpuva`. `drm_gpuvm_init/get/put`, `drm_gpuva_insert/remove/find*`, BO helpers (`drm_gpuvm_bo_create/find/evict`), lock-preparation helpers (`drm_gpuvm_prepare_*`, `drm_gpuvm_exec_*`), and split/merge map-operation builders (`drm_gpuvm_sm_map_ops_create`, `drm_gpuvm_sm_unmap_ops_create`, `drm_gpuvm_prefetch_ops_create`) define the public surface.
- Operation model: `struct drm_gpuva_op` and `struct drm_gpuva_ops` represent synthesized map/remap/unmap/prefetch work. `struct drm_gpuvm_ops` lets drivers supply custom allocators, validation, and split/merge callbacks (`sm_step_map/remap/unmap`), so drivers can embed these core structs in larger objects.
- Dependencies/integration: depends on GEM, `dma_resv`, `drm_exec`, Linux lists/RB trees. `DRM_GPUVM_RESV_PROTECTED` and `DRM_GPUVM_IMMEDIATE_MODE` govern how reservation/gpuva locking is expected to work across shared and external BOs.
- Risks/study notes: concurrency and lifetime are the hard parts. The header mixes VM-level krefs, BO-level krefs, extobj/evict side lists, and deferred cleanup (`bo_defer`). There is also a visible maintenance smell: `drm_gpuvm_resv_held` and `drm_gpuvm_resv_assert_held` are each defined twice in this header. Iterator macro `drm_gpuvm_bo_for_each_va` appears to use `(vm_bo)` instead of `(vm_bo__)`, worth validating against the implementation tree.

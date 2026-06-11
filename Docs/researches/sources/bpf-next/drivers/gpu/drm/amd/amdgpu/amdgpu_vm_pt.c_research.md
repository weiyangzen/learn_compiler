# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_pt.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_pt.c`
- Purpose: page-directory/page-table hierarchy management and range update walker for GPUVM.
- Important symbols/config: `amdgpu_vm_pt_cursor` and helpers (`_start`, `_descendant`, `_sibling`, `_ancestor`, DFS walkers) encode traversal; `amdgpu_vm_pt_clear()` initializes new tables; `amdgpu_vm_pt_create()/pt_alloc()/pt_free_root()` manage PD/PT BOs; `amdgpu_vm_pde_update()` updates parent PDEs; `amdgpu_vm_ptes_update()` is the main range writer; `amdgpu_vm_pte_fragment()` chooses fragment size for large-page/TLB efficiency.
- Dependencies: relies on `vm->update_funcs`, `amdgpu_gmc_get_vm_pde()/get_pde_for_bo()/override_vm_pte_flags()`, BO creation helpers, and VM state lists.
- Integration role: this is the hierarchy-aware engine beneath `amdgpu_vm_update_range()`: allocate missing tables, choose the correct level, program huge-page or leaf entries, and defer freeing covered subtrees until after TLB flush.
- Risks: traversal/update logic is intricate, especially the unlocked-unmap path, fragment/level comparisons, and subtree free-on-cover behavior; subtle off-by-one mistakes here would corrupt page tables rather than fail loudly.
- Study notes: start with the cursor helpers, then read `amdgpu_vm_ptes_update()` slowly. The fragment comments explain why updates sometimes target higher PDE levels instead of leaf PTs.

# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_vm.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_vm.c`
Purpose: implements Lima GPU virtual memory management on top of a software-maintained page directory / page-table tree and `drm_mm` VA allocation. Important symbols are the VA decomposition macros (`LIMA_PDE/PTE/PBE/BTE`), BO-to-VM mapping helpers (`lima_vm_bo_add`, `lima_vm_bo_del`, `lima_vm_get_va`, `lima_vm_map_bo`), and VM object lifecycle (`lima_vm_create`, `lima_vm_release`). Risks/study notes: `lima_vm_bo_del()` assumes the BO is mapped and dereferences `bo_va` without a null check, and `lima_vm_map_page()` always uses cached VM flags; study the allocation/unmap/remove rollback paths carefully because they define driver-visible VA correctness.

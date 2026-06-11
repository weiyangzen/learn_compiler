# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c`
- Purpose: SDMA-based implementation of the VM page-table update backend.
- Important symbols/config: `AMDGPU_VM_SDMA_MIN_NUM_DW/MAX_NUM_DW` bound IB sizing; `amdgpu_vm_sdma_alloc_job()` allocates paging jobs on immediate/delayed pools; `prepare/commit` translate sync objects into scheduler jobs/fences; `amdgpu_vm_sdma_update()` emits direct set-PTE commands or copies a CPU-built PTE array into VRAM via SDMA.
- Dependencies: uses `amdgpu_job_alloc_with_ib`, scheduler entities from `vm->immediate/delayed`, ring-specific VM PTE funcs (`copy_pte`, `write_pte`, `set_pte_pde`), and reservation-object dependency walking for PD/PT BOs.
- Integration role: alternate backend selected through `vm->update_funcs` for GPU-side page-table updates; integrates tightly with fence bookkeeping so delayed updates can gate later TLB flush logic.
- Risks: IB space accounting is manual (`num_dw_left`, padding, PTE payload stored at end of IB); dependency and commit splitting across multiple jobs is easy to misread and a likely regression point if op sizes change.
- Study notes: the key distinction from the CPU path is batching and fence semantics. Follow `prepare -> update -> commit` and pay attention to how unlocked updates swap `vm->last_unlocked`.

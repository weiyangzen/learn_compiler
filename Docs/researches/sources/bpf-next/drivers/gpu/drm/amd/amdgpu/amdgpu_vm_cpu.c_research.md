# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_cpu.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_cpu.c`
- Purpose: CPU-based implementation of the VM page-table update backend.
- Important symbols/config: `amdgpu_vm_cpu_map_table()` forces `AMDGPU_GEM_CREATE_CPU_ACCESS_REQUIRED` and kmaps tables; `amdgpu_vm_cpu_prepare()` waits on sync fences; `amdgpu_vm_cpu_update()` writes PTE/PDEs directly with `amdgpu_gmc_set_pte_pde()`; `amdgpu_vm_cpu_commit()` increments `tlb_seq` on flush, issues `mb()`, and flushes HDP unless a reset is already in progress.
- Dependencies: uses `amdgpu_vm_map_gart()` for system-memory mappings, reservation waits on table BOs, reset-domain semaphore, and GMC programming hook.
- Integration role: plugged into `vm->update_funcs` when `vm_update_mode` selects CPU updates, especially for large-BAR or compute configurations.
- Risks: correctness depends on all page tables being CPU-mapped beforehand and on ordering from `mb()` plus HDP flush; commit intentionally skips HDP flush when reset-domain read lock cannot be taken, so reset-time visibility relies on external reset semantics.
- Study notes: this is the simple backend. Compare it against `amdgpu_vm_sdma.c` to separate “what gets updated” from “how updates are transported.”

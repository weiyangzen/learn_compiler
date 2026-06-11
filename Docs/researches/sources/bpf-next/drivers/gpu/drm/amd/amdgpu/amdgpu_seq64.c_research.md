# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.c`
Purpose: manages a reserved pool of sequential 64-bit slots used for user-queue fences, TLB counters, and VM updates, including optional VM mapping into a process address space. Important symbols are `amdgpu_seq64_map/unmap`, `amdgpu_seq64_alloc/free`, `amdgpu_seq64_init/fini`, and the internal `amdgpu_seq64_get_va_base`. Dependencies/integration: uses a reserved VA range macro, `amdgpu_bo_create_kernel`, `drm_exec`-based locking, and VM mapping helpers (`amdgpu_vm_bo_add/map/update/del`). Risks/study notes: allocation is bitmap-based with no visible locking in this file, map/unmap require both PD and BO object locking, and the pool size is capped by `AMDGPU_VA_RESERVED_SEQ64_SIZE`.

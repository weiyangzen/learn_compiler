# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.h

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.h`
- Purpose: shared declarations for the AMDGPU TTM layer.
- Important symbols: placement IDs `AMDGPU_PL_*`; `struct amdgpu_gtt_mgr`; `struct amdgpu_ttm_buffer_entity` for scheduler entity + GART windows; `struct amdgpu_mman` as the driver-wide memory-management state; `struct amdgpu_copy_mem`; copy flag packing macros `AMDGPU_COPY_FLAGS_SET/GET`.
- Configuration surface: defines the AMD-specific placement namespace on top of `TTM_PL_PRIV`, maximum GART window transfer size (`AMDGPU_GTT_MAX_TRANSFER_SIZE`), reserved VRAM region IDs, and per-device memory manager fields such as TTM pools, move/clear entities, SDMA debug BO, and reservation bookkeeping.
- Dependencies: TTM placement/resource manager APIs, DRM scheduler, HMM, GMC, and VRAM manager interfaces.
- Integration role: internal contract between `amdgpu_ttm.c` and the rest of AMDGPU. Callers use it to initialize/finalize memory management, allocate GART space, clear/fill/copy BOs, query CPU visibility, operate userptr TTs, and export MMIO-remap SG tables.
- Risks: copy-flag bitfield layout is effectively a cross-module ABI with SDMA/copy emitters; `amdgpu_mman` is highly stateful and must be initialized/finalized in the same order as `amdgpu_ttm.c`; helper prototypes such as userptr and MMIO-remap SG APIs are easy to misuse without the locking/placement assumptions enforced in the `.c`.
- Study notes: treat this header as the map of AMDGPU memory domains and TTM extension points; the inline helpers `amdgpu_compute_gart_address()` and `amdgpu_gtt_node_to_byte_offset()` explain how the window-based copy path computes addresses.

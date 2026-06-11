## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial view of an AMDGPU ASIC register mask header for GC 11.0.0. This chunk defines C preprocessor constants for register bit shifts and masks, not executable logic. The constants encode hardware ABI details used by driver code to compose, decode, and validate MMIO/register values.

Purpose:
- Provides `__SHIFT` and `_MASK` macros for fields in GCVM, GCVML2, shader pipeline, and compute registers.
- Enables register programming without hard-coded bit positions in driver implementation files.
- Covers virtualization/MMU invalidation, page table contexts, performance counters, shader program resources, compute dispatch, and SR-IOV-style PF/VF mappings visible in this chunk.

Important symbol groups:
- `GCVM_INVALIDATE_ENG10_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: per-engine VM invalidation request fields, including VMID bitmap, flush type, L2/L1 PTE/PDE invalidation flags, fault-status clearing, logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `ENG17_ACK`: acknowledgement/semaphore fields for invalidation completion.
- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`: logical page address range fields used with invalidation engines.
- `GCVM_CONTEXT0..15_PAGE_TABLE_BASE/START/END_ADDR_*`: per-context page table base and logical page range fields.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: L2 PTE cache fragment sizing and bank selection fields.
- `GCVML2_*PERFCOUNTER*`, `GCMC_VM_L2_PERFCOUNTER*`, `GCUTCL2_PERFCOUNTER*`: VM/L2 performance counter value and selector/configuration registers.
- `GCMC_VM_FB_SIZE_OFFSET_VF0..15`: virtual function framebuffer size/offset fields.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`: VMID translation bypass/GPA mode and translation assist control.
- `GCMC_VM_MARC_*`: MARC base, relocation, length, readonly/enable, and PF/VF mapping fields for indices `0..15`.
- `GCUTC_TRANSLATION_FAULT_CNTL0/1`: default physical page address and attributes for translation fault handling.
- `SPI_SHADER_*_PS/GS/HS/LS/ESGS/LSHS`: shader program resource, checksum, user data, request control, accumulator, meshlet, and memory base fields.
- `COMPUTE_*`: compute dispatch setup, program address/resources, thread dimensions, VMID, resource limits, CU/thread management, relaunch, wave restore, user data, and dispatch tunnel/end registers.

Dependencies:
- This header depends only on the C preprocessor and integer literal semantics.
- It is intended to pair with corresponding register offset headers and common AMDGPU register helpers that apply masks/shifts.
- Macro naming implies generated register database input; consumers must know the matching register address macro from elsewhere.

Integration role:
- Used by AMDGPU kernel driver code when programming GC 11 hardware registers.
- Serves as a binary-interface contract with GPU hardware: bit positions and masks must exactly match silicon documentation.
- Likely included indirectly by GC/VM/compute/shader setup paths that write packed register values.

Risks:
- Any incorrect mask or shift can silently corrupt hardware programming, especially VM invalidation, page-table bounds, shader resource setup, or compute dispatch.
- Repeated indexed blocks are easy to update inconsistently; this chunk shows many near-identical `0..15` and `0..17` families.
- Some fields use full-width masks such as `0xFFFFFFFFL`; callers must avoid undefined or lossy behavior from signed/width assumptions on unusual build targets.
- Reserved fields are still exposed as masks in places, so driver code must avoid setting reserved bits unless hardware documentation requires it.
- This is a partial file view and begins/ends mid-content, so include guards, generation metadata, and adjacent register families are not visible here.

Study notes:
- Read macros as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- To set a field, callers typically shift a value by `__SHIFT` and apply the matching `_MASK`.
- The chunk is organized by hardware `addressBlock` comments, which are useful anchors: `gc_gcvml2*`, `gc_gcvmsharedhvdec`, `gc_gcvml2pspdec`, and `gc_shdec`.
- The GCVM sections are central for GPU virtual memory and invalidation behavior.
- The `SPI_SHADER_*` and `COMPUTE_*` sections are relevant when studying how shader binaries and compute dispatch packets become programmed hardware state.

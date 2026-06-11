## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial chunk of an AMD GC 11.0.3 register mask header. It contains C preprocessor constants for register field shifts and masks, used by low-level AMDGPU DRM code to compose, decode, and update GPU MMIO/register values. This chunk is data-only: no functions, structs, includes, or executable logic are visible.

Important symbol groups:

- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*`: per-engine address range fields for VM/TLB invalidation engines 1-17. Low registers split `S_BIT` at bit 0 and logical page low bits at bits 1-31; high registers expose a 5-bit high-page field.
- `GCVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: VM context 0-15 page-table base/start/end address fields. Base entries use full 32-bit low/high values; start/end logical page numbers use full low32 plus 4 high bits.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: global and context 0-15 PTE cache fragment configuration with `SMALLK`, `BIGK`, and `BANK_SELECT` fields.
- `GCVML2_*`, `GCMC_VM_L2_*`, `GCUTCL2_*`, `GC_ATC_L2_*`, `GCL2TLB_*`: L2/ATC/TLB performance counter data, select, mode, config, and result-control fields. These define counter select ranges, compare values, enable/clear controls, triggers, and saturation behavior.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCMC_VM_MARC_*`, `GCUTC_*`: translation/IOMMU/MARC controls. MARC entries are repeated for indices 0-15, with base, relocation, length, enable, readonly, and PF/VF mapping masks.
- `SPI_SHADER_*`: graphics shader-stage register fields for PS, GS/ESGS, HS/LSHS, and LS. These cover program addresses, resource registers, user data slots 0-31, request controls, checksums, meshlet dimensions/allocation, accumulator contribution fields, trap flags, CU enable masks, VGPR/SGPR counts, LDS sizes, WGP mode, exception enables, and image-op flags.
- `COMPUTE_*`: compute dispatch and shader program configuration fields, including dispatch initiator flags, dimensions/start/restart coordinates, thread counts, program/scratch/packet addresses, `PGM_RSRC1/2/3`, VMID, resource limits, CU destination/static thread management for SE0-SE7, relaunch payloads, wave restore address, user data slots 0-15, and dispatch tunnel/end markers.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor control/error fields, including CU mask address/control, wait timing, interrupt metadata, GFX error bits, UTCL1 controls, AQL status, and ring buffer base/control fields. The chunk ends mid-definition at `CP_RB0_CNTL__TMZ_MATCH_MASK`, so this section is incomplete.

Dependencies and integration role: this header is meant to be included by AMDGPU hardware programming code alongside matching register offset headers. Driver code can pair these `__SHIFT` and `_MASK` constants with read/modify/write helpers to program GPU registers without hard-coded bit positions.

Risks and gotchas:

- This is hardware ABI-level data; incorrect masks or shifts can misprogram GPU virtual memory, shader dispatch, performance counters, or command processor state.
- Many registers are split into low/high halves. Callers must preserve alignment and combine fields correctly, especially for address/page-number registers with partial high masks such as `0xF`, `0x1F`, `0xFF`, or `0x000FFFFF`.
- Repeated per-context/per-engine/per-SE definitions invite copy/paste mistakes; visible patterns are regular but should be mechanically verified against authoritative register specs.
- The chunk starts and ends in the middle of the file, so surrounding guard macros, includes, licensing, and adjacent definitions are not visible here.

Study notes: this file is best read as a register-field dictionary. Focus on the naming pattern: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the writable/readable field mask. The visible chunk spans VM invalidation/context setup, L2/TLB/IOMMU controls, shader-stage programming, compute dispatch setup, and command processor diagnostics/control.

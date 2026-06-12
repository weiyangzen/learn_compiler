# Chunk Research: chunk_d67d2568c34f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 4745-6722

## Scope

This chunk is the final slice of the generated MMHUB 3.3.0 shift/mask header. It is data-only preprocessor content: no structs, enums, functions, inline helpers, or executable statements are defined here. The range starts in the middle of the `MMVM_CONTEXT7_CNTL` mask block, continues through the remaining VM context-control definitions, MMVM invalidation engine fields, per-context page-table address fields, MMHUB L2 and shared MMIO/aperture fields, ATC/L2TLB performance counter fields, IOMMU/ATS controls, GPUVA translation-assist request/response fields, and ends with the file's closing `#endif`.

The chunk contains 1,643 visible `#define` directives. Each macro exposes either a `__SHIFT` value or a bit `MASK` for use with AMD register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## APIs And Data Defined

- VM context control masks: the chunk begins with the tail of `MMVM_CONTEXT7_CNTL` masks, then defines complete `MMVM_CONTEXT8_CNTL` through `MMVM_CONTEXT15_CNTL` field layouts. Each context has `ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, `PAGE_TABLE_BLOCK_SIZE`, retry-policy bits, and interrupt/default enables for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- Context disable bitmap: `MMVM_CONTEXTS_DISABLE` defines one disable bit per context 0-15.
- Invalidation engine semaphores: `MMVM_INVALIDATE_ENG0_SEM` through `MMVM_INVALIDATE_ENG17_SEM` expose a single `SEMAPHORE` bit for each invalidate engine.
- Invalidation requests: `MMVM_INVALIDATE_ENG0_REQ` through `MMVM_INVALIDATE_ENG17_REQ` share the same request layout: 16-bit `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, protection-fault status-address clearing, and `INVALIDATE_4K_PAGES_ONLY`.
- Invalidation acknowledgements: `MMVM_INVALIDATE_ENG0_ACK` through `MMVM_INVALIDATE_ENG17_ACK` define a 16-bit per-VMID acknowledgement field and a semaphore bit.
- Invalidation address ranges: `MMVM_INVALIDATE_ENG0_ADDR_RANGE_LO32/HI32` through `ENG17` define the low `S_BIT`, low logical page address bits, and high logical page address bits used by range-scoped invalidations.
- Per-context page table addresses: context 0-15 base, start, and end address register pairs are defined. Base address LO/HI fields are full 32-bit page-directory-entry pieces; start/end LO fields are 32-bit logical page numbers and HI fields expose a 4-bit high logical page number.
- L2 PTE cache fragment sizing: `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `MMVM_L2_CONTEXT0...15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` expose small-fragment size, big-fragment size, and bank-select fields.
- MMHUB L2/MMUTCL2 performance counters: `MMMC_VM_L2_PERFCOUNTER0_CFG` through `7_CFG`, `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG`, their result-control registers, and counter low/high result registers define common `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, start/stop trigger, compare, and counter fields.
- Shared host/PF/VC MMIO and aperture registers: visible fields include PCIe ATS control, NB MMIO base/limit/control, DRAM top registers, framebuffer offset/location, system aperture default/low/high addresses, AGP aperture, L1 TLB control, memory power timing, local/cacheable system memory ranges, local FB ranges and lock, steering, virtual reset, clock-gating controls, active function ID, no-allocate controls, harvest bypass, and group return fault status.
- ATC L2 and L2TLB performance counters: `MM_ATC_L2_PERFCOUNTER*` and `MML2TLB_PERFCOUNTER*` define the same counter/config/result-control shape for ATC L2 and L2 TLB blocks.
- PSP/IOMMU/translation fields: `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`, `MMVM_IOMMU_CONTROL_REGISTER`, `MMVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, translation-fault default physical page controls, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`, `MM_ATC_L2_IOV_MODE_CNTL`, TLB status, TMZ control, and L2TLB credit-safety fields.

## Control Flow

There is no runtime control flow in this chunk. The control-flow effect is indirect through macro expansion in MMIO programming code:

1. A consumer includes `mmhub_3_3_0_offset.h` for register offsets and this file for shifts/masks.
2. The consumer builds a register value with helper macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)`, which depend on `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
3. The resulting value is written through SOC15 or display register helpers.
4. Reads use the corresponding masks and shifts through `REG_GET_FIELD`.

For example, `amdgpu/mmhub_v3_3.c` uses this header to construct `MMVM_INVALIDATE_ENG0_REQ`, program context page-table base/start/end registers, set `MMMC_VM_MX_L1_TLB_CNTL`, and decode MMHUB fault status in nearby code.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants define the compile-time bitfield contract for hardware MMIO registers.
- Runtime state affected by consumers includes MMHUB VM context enablement and fault policy, page-table base/start/end programming for VMIDs, TLB/cache invalidation sequencing, system and AGP apertures, framebuffer address windows, ATS/IOMMU and translation-bypass behavior, L1 TLB policy, clock/power controls, performance counters, translation-assist request/response state, and status reporting.
- Repeated register families encode hardware topology. Context number, invalidate engine number, counter number, and address-block prefix are part of the API and select a specific hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c` includes this header with `mmhub_3_3_0_offset.h` and uses the masks/shifts with `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include this header alongside their DCN offset/mask headers and MMHUB 3.3.0 offsets for display resource setup.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h`; this chunk supplies field positions, not register addresses.
- Register helper dependencies include AMD's `REG_SET_FIELD`/`REG_GET_FIELD` macros and SOC15/display MMIO helpers. Those helpers require exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` token names.
- Hardware semantics are tied to the generated MMHUB 3.3.0 register database; neighboring MMHUB versions expose similar names but cannot be assumed identical.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently set the wrong hardware bit while the C code still compiles.
- Shift/mask pairs must stay aligned. For example, invalidation request bits are repeatedly cloned across engines 0-17; one inconsistent engine can make only that engine's TLB invalidations wrong.
- Token-pasting consumers depend on exact macro spelling. Renaming a register or field macro is an ABI break for the local C preprocessor API.
- Repetition is intentional. Validators should treat repeated layouts across contexts, engines, and perf counters as generated structure, not duplication to refactor.
- The chunk starts mid-register block: `MMVM_CONTEXT7_CNTL` shifts and earlier masks are before line 4745, while this chunk only contains the final `MMVM_CONTEXT7_CNTL` protection-fault masks.
- `MMVM_INVALIDATE_ENG*_REQ` in this MMHUB 3.3.0 range defines PDE0/PDE1/PDE2 invalidation bits, but no visible PDE3 bit. Same-family code for other MMHUB revisions may differ, so cross-version copy/paste is risky.
- Several fields are security- or isolation-sensitive, including IOMMU enablement, host translation, translation bypass by VMID, VF/PF reset, pseudo IOV mode, and VM aperture controls.
- The file closes at line 6722. Any chunk-local parser must account for the include guard having opened in an earlier chunk.

## Unresolved Cross-Chunk References

- Lines before 4745 contain the header license, include guard, early address blocks, MMVM L2 control/fault fields, and the beginning of VM context control definitions through most of `MMVM_CONTEXT7_CNTL`.
- The matching offset header is outside this chunk, so absolute register locations for these fields are not visible here.
- Runtime behavior for page-table setup, invalidation, aperture programming, and display/MMHUB integration lives in consumer C files, especially `mmhub_v3_3.c` and DCN 3.5/3.5.1 resource code.
- Field value enumerations, legal ranges, reset values, and hardware sequencing requirements are not encoded by the mask header; they must be inferred from hardware docs, generated register sources, or consuming driver code.

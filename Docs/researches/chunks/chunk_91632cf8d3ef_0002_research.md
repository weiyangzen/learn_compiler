# Chunk Research: chunk_91632cf8d3ef_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`
Line range: 2427-3013

## Scope

This chunk is the closing slice of the generated MMHUB 4.2.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, branches, loops, or runtime statements. The range defines bit shifts and masks for MMHUB VM context page-table registers, per-PF/VF PTE cache fragment-size registers, shared VF/HV/PSP-visible VM registers, ATC L2 control/cache/status/clock-gating registers, and then closes the header with `#endif`.

The requested range starts mid-register. Line 2427 contains only the mask for `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32`; its register comment and shift definition are in the previous chunk. The range ends at the file-level include-guard close on line 3013, so this chunk includes the complete tail of the header.

## APIs And Data Defined

- The public API surface is 444 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- For each field, `__SHIFT` gives the least-significant bit position and `_MASK` gives the full field mask in the 32-bit register value. Consumers use these through AMD register helpers such as `REG_GET_FIELD` and `REG_SET_FIELD`.
- `MMVM_CONTEXT13-15_PAGE_TABLE_BASE_ADDR_{LO32,HI32}` continues the VM context page-directory base-address fields. The low and high halves expose full 32-bit masks at shift 0.
- `MMVM_CONTEXT0-15_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `MMVM_CONTEXT0-15_PAGE_TABLE_END_ADDR_{LO32,HI32}` define VM aperture start/end logical page numbers. The low halves are full 32-bit page-number fields; the high halves use a 13-bit `LOGICAL_PAGE_NUMBER_HI13` mask.
- `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` plus `MMVM_L2_CONTEXT0-15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` define repeated small-page fragment size, big-page fragment size, and bank-select fields.
- The `mmhub_mmutcl2_mmvmsharedvfdec` address block contributes `MMMC_VM_PCIE_ATOMIC_SUPPORTED`, a single-bit PCIe atomic support field.
- The `mmhub_mmutcl2_mmvmsharedhvdec` address block contributes PCIe ATS control, northbridge MMIO base/limit and PCI control/arb fields, top-of-DRAM fields, steering, shared virtualization reset request, XGMI local-frame-buffer region/size, host mapping, GPU IOV enable bits, cacheable DRAM/local sysmem/LPDDR aperture ranges, APT control, and harvest bypass group masks.
- The `mmhub_mmutcl2_mmatcl2dec` address block contributes `MM_ATC_L2_*` field definitions for translation request limits, host translation limits, cache invalidation mode, fragment/ATS request sizing, L2 cache update and banking policy, cache data windows, fragment sizes, transaction limits, real-time group class mapping, busy/no-outstanding status, miscellaneous clock gating, CGTT clock control, and SDP port clock-enable controls.
- The `mmhub_mmutcl2_mmvml2pspdec` block defines PSP-visible IOMMU enable and performance optimization enable fields.
- The `mmhub_mmutcl2_mmvmsharedpspdec` block defines the framebuffer offset field `MMMC_VM_FB_OFFSET__FB_OFFSET`.

## Control Flow

There is no direct runtime control flow in this header. The macros influence execution only after included C code expands them into MMIO read/modify/write operations.

Typical consuming flow for this chunk is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c` includes both `mmhub_4_2_0_offset.h` and this `mmhub_4_2_0_sh_mask.h`.
2. Call sites read or write registers using offset macros such as `regMMMC_VM_XGMI_LFB_CNTL`, `regMMMC_VM_XGMI_LFB_SIZE`, `regMMVM_CONTEXT0_PAGE_TABLE_START_ADDR_LO32`, and `regMMMC_VM_FB_OFFSET`.
3. Helpers such as `REG_GET_FIELD` use the shift/mask macros from this header to extract fields including `MMMC_VM_XGMI_LFB_CNTL.PF_MAX_REGION`, `MMMC_VM_XGMI_LFB_CNTL.PF_LFB_REGION`, and `MMMC_VM_XGMI_LFB_SIZE.PF_LFB_SIZE`.
4. VM setup code writes page-table base, start, and end registers using the matching offset header; this chunk defines the exact bit layout expected for those register values.

Bad shifts or masks in this chunk can therefore change driver decisions about XGMI topology, framebuffer offset, VM aperture bounds, ATS/ATC behavior, IOMMU enablement, and cache or clock-gating policy even though this file itself contains no branches.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe hardware register state. Consumers use them to interpret and program MMHUB VM, ATC L2, PCIe ATS, XGMI, IOMMU, aperture, and clock-gating registers.
- VM context state covered here includes per-context page-table base continuation for contexts 13-15, full start/end logical page-number ranges for contexts 0-15, and per-context PTE cache fragment-size/bank-select policy.
- Shared virtualization state covered here includes PF/VF reset request bits, PF/VF XGMI GPU IOV enable bits, host mapping mode, PCIe atomic support, and PCIe ATS controls.
- Memory aperture state covered here includes cacheable DRAM, local sysmem, LPDDR, framebuffer offset, northbridge MMIO ranges, and top-of-DRAM fields.
- ATC L2 state covered here includes request credit/limit fields, cache banking/update/VMID policy, cache data window fields, status bits, real-time class mapping, and power/clock-gating controls.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c` is the direct MMHUB 4.2.0 consumer visible in this repository; it includes this header at lines 27-28 alongside the matching offset header.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_offset.h`. This chunk gives field layouts, not register addresses.
- Register helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET` supply the runtime access pattern that combines offsets with these masks/shifts.
- `mmhub_v4_2_0.c` uses fields from this chunk for XGMI local-frame-buffer discovery (`MMMC_VM_XGMI_LFB_CNTL`, `MMMC_VM_XGMI_LFB_SIZE`) and framebuffer offset (`MMMC_VM_FB_OFFSET`), while nearby VM setup code programs the context page-table registers described here.
- Generated MMHUB headers for other IP versions are comparison points, but the bit positions here are the MMHUB 4.2.0 contract and differ from older MMHUB revisions in several places.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit error in a `__SHIFT` or `_MASK` can silently extract the wrong hardware field or write an invalid value.
- The start and end page-table high fields are 13-bit fields in this chunk. Consumers that assume the older 4-bit high page-number shape used by some previous MMHUB revisions would truncate or overrun VM aperture programming.
- The chunk starts mid-register at `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32__PAGE_DIRECTORY_ENTRY_LO32_MASK`; validators must not report this as an orphaned mask without checking the previous chunk.
- The repeated context families must remain regular across contexts 0-15. Copy/paste drift in a single context's start/end address mask or PTE fragment-size field would compile but break only that VMID/context path.
- `MM_ATC_L2_CNTL` in this IP version uses a compact field layout starting at bits 0, 2, 4, 5, 6, 8, 10, 11, 12, 15, 17, 23, and 29. Reusing masks from older MMHUB headers would target different bits.
- Several names are capability or status fields rather than writable policy fields, such as PCIe atomic support and ATC L2 busy status. Code should not assume all masks in this generated header are safe write targets.
- The final `#endif` belongs to the full header include guard opened outside this chunk. Moving or duplicating it would affect the whole generated header, not just this line range.
- Manual edits are high risk because this is a generated ASIC register-map header. If hardware definitions change, regeneration from the authoritative register database is safer than local hand edits.

## Unresolved Cross-Chunk References

- The register comment and shift macro for `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32__PAGE_DIRECTORY_ENTRY_LO32` are in the preceding chunk.
- Earlier VM context base-address definitions for contexts 0-12 and other MMHUB L2/context control fields are outside this requested range but are needed for a full per-file picture.
- The include guard opening, license, and most preceding address blocks are outside this chunk; this range is only syntactically complete because it includes the closing `#endif`.
- Absolute register addresses require `mmhub_4_2_0_offset.h` and SOC15 base/index resolution. This chunk alone cannot identify MMIO addresses.
- Runtime semantics for many fields, especially ATC L2 cache policy, APT control, LPDDR/local sysmem aperture behavior, PSP-visible IOMMU controls, and harvest bypass groups, require hardware documentation or the consuming driver paths outside this chunk.

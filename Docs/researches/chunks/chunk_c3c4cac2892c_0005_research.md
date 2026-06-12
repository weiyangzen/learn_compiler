# Chunk Research: chunk_c3c4cac2892c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 9534-10249

## Scope

This chunk is the final slice of the generated MMHUB 1.0 shift/mask header. It contains C preprocessor register-field constants only: 556 visible `#define` entries plus register/address-block comments and the file-closing `#endif` at line 10249. There are no functions, structs, enums, storage definitions, executable statements, or local preprocessor conditionals other than the closing include guard.

The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these with matching `mm<REGISTER>` offset macros from `mmhub_1_0_offset.h` and common register helpers such as `SOC15_REG_FIELD`, `REG_GET_FIELD`, and `REG_SET_FIELD`.

## APIs And Data Defined

The chunk exports bitfield metadata for the tail of the MMHUB virtual-memory register map:

- VM context page-table end addresses: completes `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, then defines low/high end-address field metadata for contexts 4-15. The low word uses full `LOGICAL_PAGE_NUMBER_LO32` masks, and the high word uses the low 4 bits for `LOGICAL_PAGE_NUMBER_HI4`.
- `mmhub_utcl2_vml2pldec` L2 performance counter controls: `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` share `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields. `MC_VM_L2_PERFCOUNTER_RSLT_CNTL` selects counters, start/stop triggers, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate behavior.
- `mmhub_utcl2_vml2prdec` L2 performance counter readback: `MC_VM_L2_PERFCOUNTER_LO` is a full 32-bit low counter; `MC_VM_L2_PERFCOUNTER_HI` splits bits 0-15 as high counter bits and bits 16-31 as `COMPARE_VALUE`.
- `mmhub_utcl2_vmsharedhvdec` hypervisor/shared VM controls: per-VF framebuffer size/offset registers for VF0-VF15; MARC enable, base, relocation, and length fields for four regions; IOMMU enable/performance optimization; PCIe ATS control for PF plus VF0-VF15; and `UTCL2_CGTT_CLK_CTRL` clock-gating timing/override fields.
- `mmhub_utcl2_vmsharedpfdec` physical-function shared VM controls: NB MMIO/TOM/FB offset registers, system aperture default address, steering, shared virtualization reset request bits, memory light-sleep timing, cacheable DRAM and local HBM ranges, APT control, local HBM address lock, and XGMI local-framebuffer region/size controls.
- `mmhub_utcl2_vmsharedvcdec` virtual-client shared VM controls: framebuffer location base/top, AGP top/bottom/base, system aperture low/high addresses, and `MC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enablement, system access mode, unmapped access behavior, advanced driver model, ECO bits, memory type, and ATC enablement.
- ATC L2 performance counter blocks: `ATC_L2_PERFCOUNTER_LO/HI`, `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`, mirroring the VM L2 performance-counter control/readback pattern but with two ATC counters.
- VG20 MMEA EDC counters: `MMEA0_EDC_CNT_VG20`, `MMEA0_EDC_CNT2_VG20`, `MMEA1_EDC_CNT_VG20`, and `MMEA1_EDC_CNT2_VG20` define 2-bit error-count fields for DRAM, GMI, return-tag, page, I/O, and MAM memory structures.

## Control Flow

There is no runtime control flow in this chunk. Ordering is generated register-map order, moving from VM context-address fields into UTCL2 VM L2 performance counters, shared VM aperture/control registers, ATC performance counters, RAS/EDC fields, and the final XGMI LFB controls before the include guard closes.

The visible constants affect consumer control flow indirectly. Typical consumers include the offset and shift/mask headers, use token-pasting helpers to extract a field mask and shift, then read, write, or decode MMIO registers. For example, `mmhub_v1_0.c` builds RAS field tables with `SOC15_REG_FIELD(MMEA0_EDC_CNT_VG20, DRAMRD_CMDMEM_SEC_COUNT)` and related macros, so the field names and bit positions in this chunk become table data used by later error-count decoding.

## State And Data Effects

This header chunk has no local mutable state and performs no reads or writes. Its constants describe hardware state that is mutable when programmed by the AMDGPU driver:

- VM context end-address fields bound virtual address ranges for VM contexts 3-15.
- L2/ATC performance counter fields select events, configure trigger ranges/modes, clear counters, enable counters, and expose counter/compare readback fields.
- VF framebuffer size/offset, MARC, IOMMU, PCIe ATS, aperture, AGP, FB, DRAM, HBM, LFB, and TLB-control fields describe memory-translation and aperture state for PF, VF, and shared MMHUB paths.
- `MC_SHARED_VIRT_RESET_REQ` describes PF/VF reset request bits, making its field layout sensitive for virtualization flows.
- `MMEA*_EDC*` fields are consumed as RAS counter state. In `mmhub_v1_0.c`, the driver maps these masks/shifts to named correctable, deferred, and uncorrectable error counters, then clears the backing registers through matching offset entries.

The main data effect of a bad definition is not C memory corruption in this header; it is silent hardware misprogramming or mis-decoding by downstream register access code.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h` supplies matching register offsets and `_BASE_IDX` values. Examples in that file include `mmVM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, `mmMC_VM_L2_PERFCOUNTER0_CFG`, `mmMC_VM_FB_SIZE_OFFSET_VF0`, `mmVM_PCIE_ATS_CNTL`, `mmUTCL2_CGTT_CLK_CTRL`, `mmATC_L2_PERFCOUNTER0_CFG`, `mmMMEA0_EDC_CNT_VG20`, and `mmMC_VM_XGMI_LFB_CNTL`.
- Direct include sites for `mmhub_1_0_sh_mask.h` in this tree are `amdgpu/mmhub_v1_0.c`, `amdgpu/uvd_v7_0.c`, `amdgpu/vce_v4_0.c`, and `display/dc/resource/dce120/dce120_resource.c`.
- `amdgpu/mmhub_v1_0.c` directly consumes this chunk's VG20 EDC field macros in `mmhub_v1_0_ras_fields[]` and the associated EDC counter register list.
- Display hardware-sequencing code refers to `MC_VM_XGMI_LFB_CNTL` through generated register-field tables, including `PF_LFB_REGION` and `PF_MAX_REGION` masks/shifts.
- The macros depend on common AMDGPU/SOC15 helper conventions that derive `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names from field tokens. Macro spelling is therefore part of the API.
- Similar field families appear in GC/GMC/MMHUB headers for other ASIC generations, but this chunk's unprefixed MMHUB 1.0 names and values must remain synchronized with MMHUB 1.0 offsets and consumers.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can preserve, clear, set, or decode the wrong hardware bits while still compiling cleanly.
- The repeated instance families must stay aligned: VM contexts 4-15, VF0-VF15 framebuffer/ATS controls, MARC regions 0-3, MC VM L2 counters 0-7, ATC L2 counters 0-1, and MMEA0/MMEA1 EDC blocks differ mostly by suffix.
- Full-width masks such as `0xFFFFFFFFL` are valid field definitions. Consumers must not assume every macro describes a narrow field.
- The low/high address pairs split logical or physical page numbers across registers. Misusing a low mask on a high register, or vice versa, would corrupt aperture or page-table boundary programming.
- `MC_VM_XGMI_LFB_CNTL` in this MMHUB 1.0 file uses 3-bit masks for `PF_LFB_REGION` and `PF_MAX_REGION` (`0x00000007L` and `0x00000070L`). Other ASIC-local variants use wider masks, so cross-generation substitution is risky.
- RAS EDC fields are 2-bit counters densely packed across the register. A single off-by-two shift in an `MMEA*_EDC*` field would attribute hardware errors to the wrong memory structure or severity.
- `MC_SHARED_VIRT_RESET_REQ`, VF framebuffer sizing, VF ATS enable, MARC read-only/enable, and IOMMU/ATC enable fields are virtualization-sensitive; incorrect masks can affect isolation, reset targeting, or address-translation behavior.
- This file is generated-style hardware contract data. Manual edits can desynchronize it from silicon documentation, the matching offset header, and consumers that rely on token-pasted names.

## Unresolved Cross-Chunk References

- The chunk begins at `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`. The paired `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32` heading and its two macros are immediately before the requested range at lines 9531-9533.
- VM context page-table end-address definitions for contexts 0-2 are also before this chunk; this chunk only completes context 3 and covers contexts 4-15.
- The file-level license header and opening include guard (`_mmhub_1_0_SH_MASK_HEADER`) are outside this chunk; only the closing `#endif` is visible at line 10249.
- Absolute MMIO offsets, base indexes, reset defaults, and any register access sequencing are outside this chunk. They require `mmhub_1_0_offset.h`, `mmhub_1_0_default.h`, consumer driver code, or hardware documentation.
- Performance-counter event meanings for `PERF_SEL`, `PERF_SEL_END`, trigger encodings, and `PERF_MODE` values are not defined here.
- MARC, ATS, aperture, HBM, LFB, and virtualization policy semantics are only visible as field names and bit widths in this chunk; valid programming sequences and platform-specific restrictions are cross-chunk/external.

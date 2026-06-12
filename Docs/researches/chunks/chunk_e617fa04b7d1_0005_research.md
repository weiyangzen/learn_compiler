# Chunk Research: chunk_e617fa04b7d1_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`  
Line range: 9516-10265

## Scope

This chunk is the final segment of the generated AMD MMHUB 9.3.0 shift/mask header. It exports C preprocessor constants for hardware register fields in the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. There are no functions, structs, executable branches, or software-owned data objects in this range.

The visible segment starts in the middle of the VM context page-table range definitions, covers several UTCL2/MMHUB address blocks, and ends with the header guard terminator `#endif`.

## Exported API Surface

The only API surface is compile-time macros consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related generated register-table code. The chunk provides field positions and masks for these visible groups:

- `VM_CONTEXT1_PAGE_TABLE_START_ADDR_HI32` and `VM_CONTEXT2` through `VM_CONTEXT15_PAGE_TABLE_START_ADDR_{LO32,HI32}`: logical page number start-address fields. Low halves expose a 32-bit `LOGICAL_PAGE_NUMBER_LO32`; high halves expose a 4-bit `LOGICAL_PAGE_NUMBER_HI4`.
- `VM_CONTEXT0` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_{LO32,HI32}`: logical page number end-address fields with the same low/full and high/4-bit split.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`: eight L2 performance-counter configuration registers with `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields.
- `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: L2 counter selection, start/stop triggers, global enable/clear/saturate control, low 32-bit result, high 16-bit result, and compare-value fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size and offset fields split into low and high 16-bit halves.
- `VM_IOMMU_MMIO_CNTRL_1`, `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_0` through `_VF_15`: IOMMU enable, performance optimization, MMIO MARC enable, PCIe ATS translation unit size, and PF/VF ATC enable bits.
- `MC_VM_MARC_BASE_{LO,HI}_0` through `_3`, `MC_VM_MARC_RELOC_{LO,HI}_0` through `_3`, and `MC_VM_MARC_LEN_{LO,HI}_0` through `_3`: four MARC windows with base, relocation, length, enable, and readonly fields. Low fields are 4 KiB-aligned at shift `0xc`; high fields are 20-bit extensions.
- `UTCL2_CGTT_CLK_CTRL`: UTCL2 clock-gating timing and soft override fields.
- `MC_SHARED_ACTIVE_FCN_ID`, `MC_VM_XGMI_GPUIOV_ENABLE`, and `MC_SHARED_VIRT_RESET_REQ`: active PF/VF identification, XGMI GPUIOV PF/VF enables, and virtualization reset request bits.
- `MC_VM_NB_*`, `MC_VM_FB_OFFSET`, system aperture default address, cacheable DRAM/local HBM address windows, APT control, XGMI LFB control/size, and NB PCI/MMIO fields under `mmhub_utcl2_vmsharedpfdec`.
- `MC_VM_FB_LOCATION_*`, `MC_VM_AGP_*`, system aperture low/high, and `MC_VM_MX_L1_TLB_CNTL` under `mmhub_utcl2_vmsharedvcdec`.
- `ATC_L2_PERFCOUNTER_LO`, `ATC_L2_PERFCOUNTER_HI`, `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`: ATC L2 performance-counter result and control fields.

## Control Flow

There is no runtime control flow in this header chunk. Its behavior is limited to C preprocessor expansion:

1. A consumer includes the MMHUB 9.3.0 offset and shift/mask headers for a target ASIC register block.
2. The consumer references a register and field through helper macros, for example `REG_SET_FIELD(value, MC_VM_MX_L1_TLB_CNTL, ENABLE_L1_TLB, 1)`.
3. Token-pasting in the register helpers resolves the shift and mask constants from this header, then composes or extracts the requested hardware bitfield at runtime.

The repeated numbered register families are intentionally regular. VM contexts, virtual functions, MARC windows, L2 counters, and ATC counters are modeled as parallel macro sets rather than loops or tables in this file.

## State Represented

The macros describe hardware-visible MMHUB/UTCL2 state:

- VM context aperture state: per-context page-table logical start and end PFNs for contexts 0-15.
- Performance monitoring state: event selectors, selector ranges, modes, enable/clear bits, start/stop triggers, result counter selection, counter low/high values, compare values, and stop-on-saturate behavior for MC VM L2 and ATC L2 counters.
- SR-IOV and virtualization state: per-VF framebuffer size/offset, active VF/PF identification, per-VF and PF XGMI GPUIOV enable flags, and PF/VF reset request bits.
- IOMMU/ATS state: global IOMMU enable, IOMMU performance optimization enable, PCIe ATS STU, PF ATC enable, and per-VF ATC enable.
- MARC remapping state: four base/relocation/length regions with enable and readonly bits on the relocation low registers.
- Address aperture state: MMIO base/limit, framebuffer base/top/offset, AGP top/bottom/base, system aperture low/high/default, cacheable DRAM windows, local HBM windows, and XGMI LFB region/size.
- L1 TLB behavior: enable, system access mode, unmapped aperture behavior, advanced driver model enable, ECO bits, memory type, and ATC enable.
- Power and clock control state: UTCL2 clock-gating delays/overrides and memory power light-sleep setup/hold fields.

## Dependencies and Integration

This file is guarded by `_mmhub_9_3_0_SH_MASK_HEADER` and is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`, which provides the corresponding register address macros. The source-tree search in this subset did not find direct `#include` users of `mmhub_9_3_0_sh_mask.h`; the header appears to be part of the generated ASIC register contract rather than a directly referenced implementation file in the visible subset.

The macro naming and bitfield layout match the broader AMDGPU MMHUB/GFXHUB pattern. Nearby MMHUB implementations such as `mmhub_v1_8.c`, `mmhub_v3_3.c`, `mmhub_v4_1_0.c`, and `mmhub_v9_4.c` use analogous `VM_CONTEXT*_PAGE_TABLE_*` and `MC_VM_MX_L1_TLB_CNTL` fields through register helpers to program GART apertures, VM context ranges, and L1 TLB behavior. This chunk supplies the same kind of constants for the MMHUB 9.3.0 register namespace.

## Risks

- Incorrect shift or mask values would silently program the wrong hardware bits. The highest-risk visible fields are VM context start/end addresses, IOMMU/ATS enables, L1 TLB control, and framebuffer/aperture ranges because they affect address translation and memory access.
- The line range begins after `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` and `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`; whole-family validation for start-address registers requires the previous chunk.
- The file ends in this chunk, so any generated-header syntax issue here, especially around `ATC_L2_PERFCOUNTER_RSLT_CNTL` or the final `#endif`, affects inclusion of the entire header.
- Several masks use full-width or high-bit values such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`. Ad hoc consumers should avoid signed interpretation and use the established register-helper macros.
- Repeated per-context, per-VF, and per-window families can drift if regenerated or manually patched. A missing or renamed numbered macro can break token-pasting consumers even when no ordinary function reference is visible in search results.
- PF/VF control bits, reset request bits, and MARC readonly/enable bits have security and isolation implications in SR-IOV configurations if programmed with the wrong mask.

## Unresolved Cross-Chunk References

- Previous chunk: contains `VM_CONTEXT0_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`, which are needed to complete the visible start-address family.
- Previous chunk: contains the preceding VM context page-table base-address definitions for contexts 0-15; those base fields pair with the start/end range fields in this chunk for full VM context setup.
- Whole-file merge: should reconcile these shift/mask macros with `mmhub_9_3_0_offset.h` register address macros and with the ASIC-specific MMHUB implementation that actually selects MMHUB 9.3.0.
- Whole-repository merge: should determine whether MMHUB 9.3.0 is included indirectly through generated SOC header aggregation outside this subset, since no direct include was found in the searched tree.

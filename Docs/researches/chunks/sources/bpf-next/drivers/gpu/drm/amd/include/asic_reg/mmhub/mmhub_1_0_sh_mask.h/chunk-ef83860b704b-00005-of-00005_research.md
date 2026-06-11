## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and update MMHUB/UTCL2/IOMMU/ATS/performance-counter register values.

Important visible symbol groups:

- `VM_CONTEXT3_PAGE_TABLE_END_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_*`: low/high logical page number masks for VM context page-table end addresses. Low fields are full 32-bit, high fields expose 4 bits.
- `MC_VM_L2_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO/HI`: UTCL2 VM L2 performance counter selection, enable, clear, trigger, result, compare, and counter fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: per-virtual-function framebuffer size/offset fields, split into 16-bit size and 16-bit offset.
- `VM_IOMMU_*`, `VM_PCIE_ATS_CNTL*`: IOMMU enable/performance optimization and PCIe ATS/ATC enable controls, including per-VF `ATC_ENABLE`.
- `MC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly fields for four regions; low parts are page-aligned at bit 12 and high parts use 20-bit masks.
- `MC_VM_NB_*`, `MC_VM_FB_OFFSET`, aperture/default address registers, HBM/cacheable DRAM address ranges, reset request, and memory power fields: platform/framebuffer/aperture-related MMHUB configuration.
- `MC_VM_MX_L1_TLB_CNTL`: L1 TLB enable, system access mode, unmapped access, advanced driver model, memory type, and ATC enable fields.
- `ATC_L2_PERFCOUNTER*`: ATC L2 performance counter result/control definitions.
- `MMEA{0,1}_EDC_CNT*_VG20`: VG20-specific EDC count fields for SEC/DED/SED error counters across DRAM, GMI, IO, RRET/WRET tag memories, page memories, and MAM memories.
- `MC_VM_XGMI_LFB_CNTL` and `MC_VM_XGMI_LFB_SIZE`: PF LFB region/count and size fields for XGMI local framebuffer controls.
- Ends with `#endif`, so this is the tail of a guarded header.

Dependencies and integration role: this file has no functions or includes in the visible chunk; it supplies preprocessor constants consumed by AMDGPU register programming code, typically alongside register offset headers and helper macros that apply `*_MASK` and `*_SHIFT` values. The `addressBlock` comments organize definitions by hardware decode block, which helps map fields back to MMHUB submodules.

Risks:

- The chunk begins mid-token (`2__LOGICAL_PAGE_NUMBER_LO32__SHIFT`), so the first visible line is incomplete in isolation.
- These constants are hardware ABI-like definitions; incorrect masks/shifts can silently program wrong MMIO bits.
- Many repeated per-context/per-VF/per-counter definitions differ only by index, so copy/paste or generated-source drift is a realistic maintenance risk.
- Several masks use `L`-suffixed constants such as `0x80000000L`; consumers should use suitable unsigned-width handling to avoid sign/width surprises on unusual compilation targets.
- VG20-specific EDC symbols are interleaved into the generic MMHUB mask header; callers must select chip-specific fields carefully.

Study notes: read this as register metadata, not executable logic. For each field, the name pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To construct a register value, shift the field value by `SHIFT` and mask with `MASK`; to decode, mask then shift down. The comments identify the hardware block boundaries and are the best starting points for understanding which driver subsystem is likely to use each cluster.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 4.1.0 register field header. It defines preprocessor constants for register bit shifts and masks, not executable logic. The visible portion covers MM VM L2 cache controls, clock-gating controls, performance counters, shared VM aperture registers, VM context controls, invalidation engines, page table address windows, per-context cache fragment sizing, and IOMMU/translation fault controls.

Important symbol patterns:

- `*_SHIFT` constants give bit offsets within 32-bit registers.
- `*_MASK` constants give the corresponding bit masks, generally with `L` suffix.
- Repeated register families are expanded explicitly:
  - `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`
  - `MMVM_INVALIDATE_ENG0_*` through `MMVM_INVALIDATE_ENG17_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_START_ADDR_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_END_ADDR_*`
  - `MMVM_L2_CONTEXT*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`

Key configuration areas visible:

- L2 cache and bank selection:
  - `MMVM_L2_BANK_SELECT_RESERVED_CID*`
  - `MMVM_L2_CACHE_PARITY_CNTL`
  - `MMVM_L2_PTE_CACHE_DUMP_CNTL`
  - `MMVM_L2_BANK_SELECT_MASKS`
  - `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`
- Clock/power behavior:
  - `MMVM_L2_CGTT_CLK_CTRL`
  - `MMVM_L2_CGTT_BUSY_CTRL`
  - `MMUTCL2_VSCH_POWER_STATUS`
- Performance counters:
  - `MMMC_VM_L2_PERFCOUNTER*_CFG`
  - `MMUTCL2_PERFCOUNTER*_CFG`
  - `*_PERFCOUNTER_LO`
  - `*_PERFCOUNTER_HI`
  - `*_PERFCOUNTER_RSLT_CNTL`
- VM apertures and TLB:
  - `MMMC_VM_FB_LOCATION_BASE/TOP`
  - `MMMC_VM_AGP_TOP/BOT/BASE`
  - `MMMC_VM_SYSTEM_APERTURE_LOW_ADDR/HIGH_ADDR`
  - `MMMC_VM_MX_L1_TLB_CNTL`
- VM context setup:
  - `MMVM_CONTEXT*_CNTL`
  - page table base/start/end address register fields
  - `MMVM_CONTEXTS_DISABLE`
- TLB/cache invalidation:
  - `MMVM_INVALIDATE_ENG*_SEM`
  - `MMVM_INVALIDATE_ENG*_REQ`
  - `MMVM_INVALIDATE_ENG*_ACK`
  - `MMVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`
- IOMMU/translation control:
  - `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`
  - `MMVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`
  - `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`
  - `MMVM_IOMMU_CONTROL_REGISTER`
  - `MMUTC_TRANSLATION_FAULT_CNTL0/1`

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that programs MMHUB registers, likely alongside address-definition headers and register access helpers. The constants are ABI/hardware-contract relevant: callers rely on these exact masks and shifts to encode register writes and decode register reads.

Integration role: this file bridges AMD MMHUB hardware documentation/generated register descriptions into C macros usable by the DRM AMDGPU kernel driver. It does not own policy; it supplies low-level field definitions for VM setup, fault handling, cache invalidation, power/clock control, and performance instrumentation.

Risks:

- Any incorrect mask or shift can cause silent hardware misprogramming.
- Repeated generated families make copy/paste or generator errors hard to see manually.
- Many fields are security/stability sensitive, especially VM context permissions, fault-default behavior, IOMMU enablement, and translation bypass VMID masks.
- The chunk starts mid-file and ends at `#endif`, so include guards, license, register address definitions, and earlier field families are not visible here.

Study notes:

- Treat this as hardware ABI data, not normal application code.
- When reading driver code using these macros, pair each `*_MASK` with its matching `*_SHIFT`.
- The invalidation engine blocks are especially relevant for VM/TLB flush behavior.
- The context control blocks expose the major GPU VM fault policy knobs: retry behavior, interrupt enablement, default handling, and read/write/execute/secure fault handling.
- The page table base/start/end register families show that this MMHUB version supports 16 VM contexts and 18 invalidation engines in the visible definitions.

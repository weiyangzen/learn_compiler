## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

This chunk is the tail of an AMDGPU MMHUB 1.7 register-offset header. It defines C preprocessor constants mapping MMHUB memory-management register names to numeric register offsets, plus matching `_BASE_IDX` constants. The visible content is entirely declarative: no functions, structs, control flow, or runtime logic.

Important symbols include the final VM context page-table end address registers for contexts 14 and 15, then several MMHUB shared virtualization and aperture register blocks:

- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32/HI32` and `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32/HI32`: low/high 32-bit page-table end address registers for VM contexts 14 and 15.
- `regMC_VM_FB_SIZE_OFFSET_VF0` through `regMC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size/offset registers.
- `regMC_VM_MARC_BASE_*`, `regMC_VM_MARC_RELOC_*`, `regMC_VM_MARC_LEN_*`: four indexed MARC base, relocation, and length register pairs split into low/high halves.
- `regVM_PCIE_ATS_CNTL` and `regVM_PCIE_ATS_CNTL_VF_0` through `_VF_15`: PCIe ATS control registers for PF/global and per-VF use.
- `regMC_SHARED_ACTIVE_FCN_ID`, `regMC_VM_XGMI_GPUIOV_ENABLE`: shared virtualization / GPU IOV related controls.
- `regMC_VM_FB_OFFSET`, aperture defaults, steering, virtual reset, power, cacheable DRAM, local HBM, XGMI LFB, and host mapping controls in `mmhub_utcl2_vmsharedpfdec`.
- `regMC_VM_FB_LOCATION_BASE/TOP`, AGP aperture, system aperture low/high, and `regMC_VM_MX_L1_TLB_CNTL` in `mmhub_utcl2_vmsharedvcdec`.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code or generated register-access helpers that use `reg*` constants with MMIO read/write macros. The `_BASE_IDX` values are all `0` in this visible chunk, so consumers likely combine these constants with a register base table or ASIC-specific accessor convention elsewhere.

Integration role: this file provides ABI/binary-tooling-relevant hardware register addresses for MMHUB 1.7. Correct numeric values are critical because driver code will program GPU memory-management, virtualization, aperture, ATS, XGMI, and framebuffer mapping behavior through these offsets.

Risks and study notes:

- This appears generated or vendor-derived; manual edits are high risk because a one-value drift can target the wrong hardware register.
- Many registers are indexed sequences. The visible offsets are mostly contiguous, so gaps such as missing `0x0cf0`, `0x0d09`, and `0x0d0a` may be intentional reserved holes.
- Low/high address pairs must be programmed consistently by consumers; this header only names offsets and does not encode ordering or atomicity requirements.
- Per-VF registers span VF0-VF15, indicating SR-IOV/GPU virtualization relevance. Consumers should avoid assuming a smaller VF count unless guarded elsewhere.
- The chunk ends with `#endif`, so this is the closing portion of the header; include guards and earlier register blocks are not visible here.

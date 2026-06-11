## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is the tail of an AMDGPU ASIC register shift/mask header for MMHUB 3.0.2. It defines bit positions and masks for selected MMHUB/MMU translation-control registers, then closes the header guard.

Important visible symbols:

- `MMMC_VM_MX_L1_TLB_CNTL__ENABLE_ADVANCED_DRIVER_MODEL_MASK`
- `MMMC_VM_MX_L1_TLB_CNTL__ECO_BITS_MASK`
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS__SHIFT`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS__SHIFT`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS_MASK`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS_MASK`
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE__SHIFT`
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE_MASK`
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB_MASK`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_PHYSICAL_PAGE_ADDRESS_MSB__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_IO__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_SPA__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_SNOOP__SHIFT`
- Corresponding `MMUTC_TRANSLATION_FAULT_CNTL1__..._MASK` constants

The definitions expose register field layout: VMID translation bypass uses lower 16 bits for bypass VMIDs and upper 16 bits for GPA-mode VMIDs; GPUVA VMID translation assist has a single enable bit; translation fault control splits a default physical page address into LSB and 4-bit MSB fields, with additional IO, SPA, and snoop flags.

Dependencies are purely preprocessor-level. This chunk defines constants only; consumers are expected to combine masks and shifts with register read/write helpers elsewhere in the AMD DRM driver. The visible comments indicate the address block `mmhub_mmutcl2_mmvml2pspdec`, tying these fields to MMHUB MMU/TCL2 translation and fault-handling configuration.

Integration role: this header is ABI/binary-tooling-relevant because incorrect masks or shifts would program GPU MMU registers incorrectly. It likely feeds low-level MMHUB setup paths that configure VMID behavior, GPU virtual address translation assistance, translation bypass, and default behavior on translation faults.

Risks:

- These constants must match the hardware specification exactly; off-by-one shifts or masks could silently corrupt MMU behavior.
- `L` suffixes make constants long integers, which is conventional here but consumers should still avoid signed-width surprises when composing 32-bit register values.
- Fault default physical address is split across two registers; callers must coordinate LSB/MSB fields consistently.
- This is a partial file view, so include guards, register address definitions, and related helper macros are not visible here.

Study notes: read these macros as field definitions, not behavior. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which lets driver code construct values with mask/shift operations while keeping ASIC-specific layout isolated in generated-style headers.

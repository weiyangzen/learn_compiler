## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.3 register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and test MMIO register values for the VCN/UVD video engine, JPEG rings, MMSCH scheduler, LMI memory interfaces, GPU IOV, power management, RAS, and ring-buffer control paths.

Important symbol patterns:

- Every register block is represented as comments plus `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are 32-bit constants with `L` suffix, often full-width (`0xFFFFFFFFL`) for data/address low/high registers.
- Address blocks visible here include `aid_uvd0_mmsch_dec`, `aid_uvd0_slmi_adpdec`, repeated `aid_uvd0_uvd_jrbcN_uvd_jrbc_dec`, and repeated `aid_uvd0_uvd_jmiN_uvd_jmi_dec`.
- The chunk begins mid-token: `fine UVD_PGFSM_STATUS...`, indicating the provided view starts inside a preceding `#define`.

Major functional areas:

- Power and gating: `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_PGFSM_STATUS`, `UVD_DPG_PAUSE`, `UVD_VCLK_DS_CNTL`, `UVD_DCLK_DS_CNTL`.
- Feature/version discovery: `VCN_FEATURES`, `UVD_VERSION`, `UVD_FW_VERSION`.
- Ring buffers and doorbells: `VCN_RB_DB_CTRL*`, `VCN_JPEG_DB_CTRL*`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, `UVD_RB_*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_RB_*`.
- MMSCH scheduler: `MMSCH_UCODE_*`, `MMSCH_SRAM_*`, `MMSCH_CTL`, `MMSCH_CNTL`, interrupts, VM busy/status, VF mailbox, scratch, GPU IOV command/status blocks.
- Virtualization/IOV: `UVD_GPUIOV_STATUS`, `MMSCH_GPUIOV_*`, VF context/GPCOM address/size/VMID/mailbox registers.
- RAS/error handling: `UVD_RAS_*`, `VCN_RAS_CNTL_MMSCH`, `CC_UVD_VCPU_ERR*`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_PF_STATUS`.
- JPEG command engines: repeated `UVD_JRBC1` through `UVD_JRBC7` register masks for write/read pointers, IB size, conditional-read timers, soft reset, status, preempt commands, fence data, and scratch.
- JPEG memory interface instances: repeated `UVD_JMI1` through partial `UVD_JMI5`, covering JPEG page-fault control, JRBC/JPEG LMI controls, VMIDs, 64-bit BAR low/high pairs, swap control, atomic control, and drop bits.

Dependencies and integration role:

- This header has no functions or runtime logic; it is a compile-time register layout dependency for AMDGPU kernel driver code.
- It is likely paired with an offset header for the same IP version; this file supplies field layout while other headers supply register addresses.
- Driver code typically uses these masks/shifts with MMIO helpers to write fields without hard-coding bit positions.

Risks:

- Values are hardware ABI: changing a shift or mask can silently break register programming.
- Repeated instance blocks (`JRBC1`-`JRBC7`, `JMI1`-`JMI5`) are easy to miscopy; names differ only by index.
- Some identifiers contain apparent typos preserved from hardware specs, e.g. `FUNCTINO_ID`; consumers must use the exact macro names.
- Multi-register 64-bit addresses are split into low/high fields; programming order and alignment are external concerns not visible here.
- The chunk boundary truncates the first and last visible lines, so this view should not be treated as a complete header.

Study notes:

- Read macro names structurally: `REGISTER__FIELD__SHIFT` gives the right shift count, and `REGISTER__FIELD_MASK` gives the already-positioned mask.
- Ring pointer fields commonly start at bit 4 with mask `0x007FFFF0L`, implying low bits are not part of the pointer field.
- Many BAR/address low/high fields are full-width, while VMID fields are usually 4-bit nibbles.
- Status/control pairs often share adjacent bits, for example status/ack, enable/hit, request/ack, or occurred/clear fields.
- Treat this file as generated register metadata rather than hand-authored logic; correctness comes from matching the hardware register specification.

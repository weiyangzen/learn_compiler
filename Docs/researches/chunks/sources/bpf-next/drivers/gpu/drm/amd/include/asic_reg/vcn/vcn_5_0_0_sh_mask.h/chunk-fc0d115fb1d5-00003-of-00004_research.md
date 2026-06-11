## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial generated-style AMDGPU register bitfield header for VCN 5.0.0. This chunk defines only C preprocessor constants: each hardware register field has a `__SHIFT` and `__MASK` macro used to pack, clear, or decode MMIO register values. No functions, structs, includes, or executable logic are visible.

Purpose: describe the hardware ABI for VCN/JPEG/UVD register fields. The visible address blocks cover JPEG decoder/JMI/LMI controls, JPEG common interrupt and memcheck registers, clock/power gating, DPG/power status, feature/version reporting, ring-buffer doorbell controls, MMSCH/UMSCH scheduling registers, MES control/status/debug registers, SLMi adapter BAR/VMID controls, context-indirect scratch/clock gating controls, and LMI memcheck/CRC registers.

Important symbol groups:
- JPEG/JMI/LMI: `UVD_JPEG_DEC_PF_CTRL`, `UVD_LMI_JRBC_CTRL`, `UVD_LMI_JPEG_CTRL`, `UVD_JMI_DEC_SWAP_CNTL`, `UVD_JMI_ATOMIC_CNTL`, plus many low/high `64BIT_BAR` fields for memory base addresses.
- Interrupts and errors: `JPEG_SYS_INT_*`, `JPEG_MEMCHECK_SYS_INT_*`, `UVD_MEMCHECK_SYS_INT_*`, `UVD_MEMCHECK_VCPU_INT_*`, with enable/status/ack field sets.
- Power/clock/security: `JPEG_CGC_*`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_RAS_*`.
- Capabilities/versioning: `VCN_FEATURES`, `UVD_VERSION`, `UVD_FW_VERSION`, `UVD_GPUIOV_STATUS`.
- Rings/doorbells: `VCN_*_DB_CTRL`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, `UVD_RB_*PTR*`, `UVD_AUDIO_RB_*PTR`.
- Scheduler/MES: `MMSCH_*`, `VCN_UMSCH_*`, `UMSCH_*`, `VCN_MES_*`; MES registers include instruction/data cache controls, machine-status-like debug/state registers, interrupt data slots, local apertures, and DC aperture controls.

Dependencies are implicit: this header is meant to be paired with register address headers and AMDGPU register access helpers elsewhere. The naming convention assumes consumers know to combine `*_MASK` with `*_SHIFT` when preparing or extracting bitfields.

Integration role: low-level AMDGPU VCN code uses these constants when programming hardware registers for video/JPEG decode/encode, memory mappings, VMID selection, interrupt routing, power management, scheduler setup, and fault reporting. These constants are part of the driver-to-hardware contract; changing a value changes MMIO behavior.

Risks:
- The file is likely generated; manual edits risk silent hardware misprogramming.
- Many 64-bit addresses are split into low/high registers; incorrect ordering or missing alignment shifts can corrupt GPU memory access.
- Several fields use nonzero shifts for pointer/base values, implying alignment requirements visible in masks like `0xFFFFFFC0L`, `0xFFFFF000L`, or `0x007FFFF0L`.
- Some names contain hardware-spec spelling quirks such as `OCCURED` and `DEPRACATED`; consumers may depend on these exact macro names.
- Interrupt status/ack registers are defined, but write semantics are not visible in this chunk, so handling cannot be inferred from masks alone.

Study notes: read this as a register map, not normal application code. The `addressBlock` comments are the best navigation anchors. For any register operation, first find the register address in the companion address header, then use this file’s mask/shift pair to prepare the value. Repeated patterns across enable/status/ack registers are intentional and should be compared carefully rather than refactored by assumption.

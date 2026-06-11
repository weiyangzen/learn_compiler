## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

Partial header chunk defining AMD VCN 4.0.3 register field shifts and masks. This section is pure preprocessor metadata: no functions, types, storage, or executable logic. It is intended to pair with register address headers so driver code can construct, extract, and update bitfields for UVD/VCN JPEG, JRBC, LMI, JMI, clock-gating, scratch, interrupt, CRC, and memcheck registers.

Important symbol families visible here:

- `UVD_JMI5_*`, `UVD_JMI6_*`, `UVD_JMI7_*`: repeated per-JMI decode blocks for JPEG/JRBC memory interface controls.
- `*_JPEG_DEC_PF_CTRL`: prefetch handling disable and software gating bits.
- `*_UVD_LMI_JRBC_CTRL`, `*_UVD_LMI_JPEG_CTRL`: arbitration wait enables, max burst fields, read/write swap fields.
- `*_JPEG_LMI_DROP`: drop controls for JPEG/JRBC read/write/atomic paths.
- `*_VMID`: VMID selectors for IB, RB, JPEG, preempt, and atomic write paths.
- `*_64BIT_BAR_LOW/HIGH`: low/high halves of 64-bit base-address-style registers, each exposing full 32-bit payload masks.
- `*_UVD_JMI_DEC_SWAP_CNTL`, `*_UVD_JMI_ATOMIC_CNTL`, `*_ATOMIC_CNTL2`: byte/lane swap and atomic path control fields.
- `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, `UVD_CGC_CTRL2`: memory light-sleep/deep-sleep/shutdown and dynamic clock ramp controls.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`: full-width software scratch registers.
- `UVD_IH_SEM_CTRL`: interrupt/semaphore stall, clean status, VMID, user data, and ring ID fields.
- `UVD_LMI_CRC*`: full-width CRC32 fields.
- `UVD_MEMCHECK_*`: interrupt enable/status/ack masks for system and VCPU memory-check error reporting, split across first and second status/ack register sets.

Dependencies are implicit C preprocessor usage only. Consumers must include this header from AMDGPU/DRM register programming code and combine these macros with register address definitions from adjacent generated ASIC headers. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which lets call sites use common AMDGPU bitfield helpers or manual mask/shift operations.

Integration role is hardware ABI-adjacent: these constants describe the exact MMIO register layout expected by VCN 4.0.3 hardware. Correctness matters for power management, memory-interface setup, address programming, preemption fences, JPEG decode paths, interrupt handling, and error acknowledgement. The repeated JMI5/JMI6/JMI7 blocks suggest multiple similar decode/JMI instances with identical field layouts in this visible range.

Risks and gotchas:

- This is generated-style register metadata; hand edits are high risk because a one-bit shift or mask error can silently misprogram hardware.
- Many fields are full-width `0xFFFFFFFFL`; consumers must still preserve 64-bit low/high ordering and avoid truncation when composing addresses.
- `L` suffix type width can vary by platform ABI, though Linux kernel builds typically handle these constants in unsigned register-width contexts. Call sites should avoid signed interpretation.
- Error enable/status/ack layouts differ between `SYS`, `VCPU`, `MEMCHECK2_SYS`, and `MEMCHECK2_VCPU`; similar names do not guarantee identical bit positions.
- This chunk begins mid-file, with an apparent truncated first line before `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL__DEC_PF_SW_GATING_MASK`; the complete surrounding header guard and earlier definitions are not visible here.

Study notes: read these macros as a hardware register map, not as application logic. The useful pattern is identifying a register block, then matching each field’s `SHIFT` and `MASK`. For driver archaeology, search call sites for the register basename, for example `UVD_JMI6_UVD_JMI_ATOMIC_CNTL` or `UVD_CGC_MEM_CTRL`, then verify that writes preserve unrelated bits and use the matching instance prefix.

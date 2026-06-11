## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`

This chunk is the latter portion of an AMDGPU generated register bitfield header for VCN 2.6.0. It defines `#define` constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only C preprocessor metadata, not executable logic.

Important visible register groups include JPEG ring-buffer controller fields, encoder JRBC fields, MPC decoder cache/control fields, UVD power-gating and dynamic power-gating fields, RBC decode ring/semaphore controls, UVD top-level decode/interrupt/clock-gating controls, ring buffer base/size/pointer registers, context/scratch registers, and MPEG2/DXVA-related fields.

Key symbol families:
- `UVD_JRBC_*` and `UVD_JRBC_ENC_*`: JPEG decode/encode ring buffer and indirect buffer status, write/read pointers, sizes, preemption commands, fence data, soft reset, status, and timeout controls.
- `UVD_MPC_*`: motion/picture cache counters, pitch, replacement/urgent/test modes, mux/ALU selection, performance counters, and indirect index/data access.
- `UVD_PGFSM_*`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_DPG_*`: power-gating state/configuration, snoop disable bits, DPG pause, local memory access controls, cache BAR/VMID fields, and page-fault status.
- `UVD_RBC_*`, `UVD_SEMA_*`, `UVD_ENGINE_CNTL`: decode ring-buffer controller configuration, write-pointer polling, swap controls, VCPU access, semaphore command/address/timeout controls, and engine start.
- `UVD_STATUS`, `UVD_SOFT_RESET*`, `UVD_CGC_*`, `UVD_SUVD_CGC_*`: top-level busy/status bits, soft reset bits for many subblocks, clock-gating gate/status/control masks, and scalable UVD clock-gating fields.
- `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`: interrupt enable/status/ack/route definitions for VCPU, system, SUVD, encoder VCPU, and master interrupt aggregation.
- `UVD_RB_*`, `UVD_OUT_RB_*`: multiple ring buffer base low/high, size, read pointer, and write pointer fields.
- `UVD_GP_SCRATCH*`, `UVD_SCRATCH*`: full-width scratch register data fields.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: firmware/system command and mailbox-style communication fields.
- `UVD_VERSION`, `UVD_FW_VERSION`: version reporting bitfields.

Dependencies are implicit: this header is intended to be included by AMDGPU driver code that already knows the corresponding register addresses, likely from a paired offset header. The constants depend on C preprocessor semantics and fixed-width MMIO register conventions. There are no includes or type dependencies visible in this chunk.

Integration role: these masks and shifts are used by driver code to compose, extract, poll, acknowledge, and clear hardware register fields safely. The file separates symbolic register field layout from operational code, making ASIC-specific VCN programming code readable and reducing hard-coded bit arithmetic in the driver.

Risks and caveats:
- This is a partial chunk; earlier definitions, include guards, register address constants, and paired headers are not visible.
- The first visible line appears truncated: `VD_JRBC_IB_BUF_STATUS__IB_BUF_VALID__SHIFT 0x0` lacks the visible `#define` prefix and leading `U`, suggesting the chunk begins mid-line or after a cut boundary.
- Values are hardware ABI: changing any mask or shift can silently break MMIO programming, interrupts, reset sequencing, power management, or ring buffer operation.
- Many fields are write-one/ack/clear style by naming convention, but the chunk does not document access semantics. Callers must rely on hardware docs or surrounding driver code.
- Several masks use `L` suffixes and full 32-bit high bits such as `0x80000000L`; consumers should avoid signedness assumptions in expressions.

Study notes:
- Read this as generated register metadata, not policy logic.
- Pair every `*_MASK` with its matching `*_SHIFT`; common usage is `(value << SHIFT) & MASK` or `(reg & MASK) >> SHIFT`.
- Address-block comments are useful navigation markers: `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_pg_dec`, `uvd0_uvd_rbcdec`, and `uvd0_uvddec`.
- The most operationally sensitive areas are ring-buffer pointer/size/base fields, interrupt status/ack fields, soft reset bits, clock/power-gating controls, semaphore timeout fields, and page-fault status/clear bits.

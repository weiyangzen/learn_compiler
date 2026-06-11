## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.0 register bitfield mask/shift header. It defines C preprocessor constants for register fields: every register field generally has a `__SHIFT` value and a corresponding `__MASK` value, intended for constructing, extracting, or testing MMIO register values in AMDGPU VCN driver code.

Important symbol families visible here:

- `*_SUVD_CGC_CTRL`: repeated clock-gating control layouts for SUVD sub-blocks such as `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. These expose mode bits for subunits like `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `ENT`, `IME`, `SAOE`, `AVM`, `SIT_NXT_*`, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- `UVD_*_INT_EN`, `UVD_*_INT_STATUS`, `UVD_*_INT_ACK`: interrupt enable/status/ack bit layouts for VCPU, SYS, SUVD, encoder VCPU, and secondary interrupt registers. These include software ringbuffer interrupts, semaphore timeouts, page-fault reporting, firmware request/ack bits, AVM/MIF/MPRD events, and job start/done signaling.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: host/firmware command and message mailbox-style fields, with command send/source bits and 32-bit data payload masks.
- Ringbuffer and context fields: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered variants `2` through `4`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_RB_CNTL`, `UVD_RBC_*`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`. Alignment is encoded in masks/shifts, e.g. base-low fields start at bit `0x6`, size fields at bit `0x4`.
- Engine/control/reset fields: `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`, `UVD_JOB_START`, `UVD_JOB_DONE`.
- Clock/power/status fields: `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `UVD_FW_POWER_STATUS`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`.
- Address block markers visible in comments: `uvd0_ecpudec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_rbcdec`, and `uvd0_lmi_adpdec`. These divide register definitions by hardware block area.
- LMI address/register aperture fields: many `UVD_LMI_*_64BIT_BAR_LOW/HIGH` definitions expose low/high 32-bit halves of 64-bit base-address registers for RE, IT, MP, CM, DB, RBC, VCPU cache/noncache, MIF current/ref/BSP/BSD paths, privacy/imagepaste paths, and others.
- Performance/arbitration/cache configuration: `UVD_MPC_*` counters and controls, `UVD_LMI_ARB_CTRL2`, `UVD_ADP_ATOMIC_CONFIG`, VMID packing registers like `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` and `UVD_LMI_VCPU_NC_VMIDS_MULTI`, and latency counters such as `UVD_LMI_LAT_CTRL`, `UVD_LMI_LAT_CNTR`, `UVD_LMI_AVG_LAT_CNTR`.

Dependencies are implicit: this header provides constants only, with no functions, types, includes, or executable logic visible in the chunk. It is meant to be consumed by AMDGPU/DRM C source that performs register reads/writes, typically alongside address-definition headers for the same ASIC generation. The visible constants are ABI/binary-tooling relevant because they encode hardware register layouts exactly; changing a mask or shift changes the MMIO protocol used by the driver.

Integration role: this file is a low-level hardware contract layer for VCN 4.0.0. Higher-level driver code can use these macros to build register values without hard-coding bit positions. The repeated `*_EN`, `*_STATUS`, and `*_ACK` triplets suggest common interrupt handling flows: enable bits, read status, then write ack masks. The base/size/bar fields support ringbuffer setup, VCPU memory windows, firmware communication, cache/noncache regions, and LMI/MIF address routing.

Risks and gotchas:

- The chunk begins mid-file and ends mid-definition at `UVD_LMI_SPH__STS__SHIFT`, so include guards, license text, earlier register fields, and later masks are not visible.
- Many similarly named macros differ only by register prefix. Copy/paste mistakes between `EN`, `STATUS`, and `ACK`, or between VCPU/SYS/SUVD variants, would silently program the wrong bit.
- Some corresponding logical events occupy different bit positions across related registers, e.g. secondary VCPU interrupt status/ack/en fields do not all share identical shifts. Code should use the exact macro for the target register, not reuse another register’s bit number.
- Address and ringbuffer fields encode alignment by omitting low bits in masks. Callers must shift and mask consistently; writing raw byte addresses without respecting `*_SHIFT`/`*_MASK` can truncate or misalign hardware pointers.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be handled with unsigned-width care in C expressions to avoid sign-extension or type surprises on unusual build paths.

Study notes: treat this header as data, not logic. The useful way to read it is by hardware subsystem: clock gating, interrupts, firmware mailbox, ringbuffers, reset/control, status/power, VCPU cache windows, MPC decode, RBC command processor, and LMI address apertures. For driver debugging, these macros identify which bit in a register corresponds to a failed interrupt, stuck busy bit, reset status, firmware mailbox state, or incorrectly programmed memory aperture.

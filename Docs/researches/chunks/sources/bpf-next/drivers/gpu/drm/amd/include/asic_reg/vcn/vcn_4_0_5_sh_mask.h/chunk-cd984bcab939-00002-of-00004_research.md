## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.5 register bitfield header. It defines `#define` constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The file is meant to be consumed by AMDGPU/DRM register programming code that reads or writes VCN/UVD hardware registers.

Important symbol groups visible here:

- `*_SUVD_CGC_CTRL`: repeated clock-gating control fields for blocks such as `SAOE`, `SCM`, `SDB`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Most share identical mode bits for sub-blocks like `SRE_MODE`, `SIT_MODE`, `SMP_MODE`, `AVM_0_MODE`, `SIT_NXT_*`, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Interrupt control/status/ack groups: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_ACK`, `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`, `UVD_SUVD_INT_*`, and `UVD_SUVD_INT_*2`. These map individual interrupt sources to enable/status/ack bits, including ring-buffer interrupts, firmware-driver messages, SUVD events, AVM, clock switch, MIF, and semaphore timeout faults.
- Command/mailbox and GPCOM fields: `UVD_GPCOM_*`, `UVD_IOV_MAILBOX*`, `UVD_STATUS`, and `UVD_GPCOM_VCPU_CMD` define command/data payload layout and status flags.
- Ring buffer and job registers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered RB variants, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_*`, `UVD_JOB_START`, and `UVD_JOB_DONE` expose base-address alignment, size fields, write-pointer polling, arbitration, and buffer status.
- Reset and clock status groups: `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_STATUS2`.
- VCPU/cache configuration: `UVD_VCPU_CACHE_OFFSET*`, `UVD_VCPU_CACHE_SIZE*`, `UVD_VCPU_NONCACHE_*`, `UVD_VCPU_CNTL`, trace/indirect access registers, and VMID mapping registers.
- Decode/memory path blocks: address-block comments identify `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`. LMI definitions include many low/high 64-bit BAR registers for RE/IT/MP/CM/DB/RBC/VCPU/MIF surfaces and control/status/perf counters.

Dependencies are implicit: consumers need the matching register-address header and helper macros or manual bit operations to combine these masks/shifts with MMIO register accesses. This file itself only provides bit layout constants.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code depends on these exact numeric values to program firmware, ring buffers, interrupts, memory BARs, clock gating, reset sequencing, and decode pipeline behavior for the VCN 4.0.5 ASIC generation.

Risks:

- Bit positions are hardware-contract values; a wrong mask or shift can cause silent misprogramming, hangs, bad interrupt handling, or memory access faults.
- Many repeated `*_SUVD_CGC_CTRL` layouts look mechanically generated. Copy/paste drift is hard to spot, especially where some blocks omit fields such as `AVM_0/1` and `SIT_NXT_*` in `UVD_MPBE0/1`.
- Several masks use high bits such as `0x80000000L`; consumers should use unsigned-aware operations where needed.
- Address fields encode alignment, for example ring-buffer base low fields shift by `0x6` and mask with `0xFFFFFFC0L`; callers must preserve required alignment.

Study notes: read this as a register schema, not handwritten driver logic. Pair each `*_MASK` with its `*_SHIFT`; fields ending in `_EN`, `_ACK`, `_STATUS`, `_SOFT_RESET`, `_CLK`, `_VMID`, `BAR_LOW/HIGH`, and `RB_*` signal the main hardware control surfaces. The address-block comments are useful anchors for grouping definitions by hardware submodule.

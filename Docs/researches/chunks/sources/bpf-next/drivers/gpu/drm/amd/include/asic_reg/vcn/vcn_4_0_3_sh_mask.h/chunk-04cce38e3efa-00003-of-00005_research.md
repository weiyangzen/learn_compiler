## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for VCN 4.0.3, defining `#define` constants for register field shifts and masks. It contains no executable logic, types, includes, or functions; its role is to let driver code compose, extract, and update MMIO register values using stable symbolic names.

Important visible register groups include LMI/JMI memory interface controls, JPEG decode blocks, JPEG ring-buffer control, ECC/RAS error status, interrupt enable/status/ack registers, memory-check error reporting, clock/power gating, performance counters, and PGFSM power-state fields. Naming follows the AMD convention:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Major visible symbols/configuration areas:

- `UVD_LMI_*`: VCPU cache/NC VMIDs, latency counters, SPH/status, coherency, urgent controls, credits, swap controls, prefetch control, BAR low/high address fields, and RAS control.
- `UVD_JPEG_*` / `JPEG_DEC_*`: JPEG decode command/control, ring base/read/write pointers, SPS metadata, interrupt bits, tier controls, output buffers, pitches, tiling/address configuration for GFX8/GFX10, soft reset.
- `VCN_*_ERR_STATUS_*`: repeated CE/UE ECC/parity/error status layouts for video/JPEG memory blocks, with validity flags, address/memory id fields, counts, poison/reserved bits, and `Err_clr`.
- `UVD_JRBC0_*`: JPEG ring-buffer command processor fields for RB/IB pointers, size, timers, urgent control, status, preemption, fence data, and scratch.
- `UVD_JMI0_*` / `UVD_JMI_*`: JPEG memory-interface arbitration, VMIDs, 64-bit BAR pairs, swap control, atomic write control, urgent/QoS, latency/perf counters, clean status, and reset.
- `JPEG_SYS_INT_*`, `JPEG_MEMCHECK_SYS_INT_*`: system interrupt enable/status/ack masks for up to eight decode JPEG cores, JRBC instances, page-fault reports, RAS control, and memory-check high/low read/write violations.
- `JPEG_CGC_*`: clock-gating control/status and memory light/deep/shutdown sleep controls for JPEG decode/encode/common blocks.
- `UVD_PGFSM_CONFIG` / `UVD_PGFSM_STATUS`: visible start of power-gating FSM configuration/status fields for multiple UVD subdomains.

Dependencies are implicit: this header is meant to be included by AMDGPU VCN/JPEG driver code alongside matching register-address headers. The macros depend on C preprocessor use and integer bit operations; values use `L` suffixes and assume 32-bit register fields unless split into low/high 64-bit BAR registers.

Integration role: this file is part of the hardware ABI surface between the kernel driver and AMD VCN/JPEG blocks. Driver code likely uses these masks with register read/modify/write helpers to configure memory VMIDs, address swizzling, interrupts, reset sequencing, clock/power gating, RAS reporting, and JPEG command rings. Correctness here is hardware-critical because these constants describe bit positions, not software policy.

Risks visible in this chunk:

- The chunk begins mid-line (`3_VMID_MASK ...`) and ends truncated (`#de`), so this is only a partial view and cannot be treated as a complete valid header.
- Manual edits would be risky; a one-bit mask or shift error can corrupt MMIO programming, break decode, misroute VMIDs, mask interrupts, or mis-handle ECC/RAS status.
- Many repeated per-core fields are easy to confuse, especially `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK`, which share layouts but have different semantics.
- Low/high 64-bit BAR fields must be programmed consistently; using only one half or mixing read/write/preempt/JRBC/JPEG BAR symbols would misdirect DMA.
- Some fields are status or acknowledge/clear bits (`Err_clr`, `INT_ACK`, reset status); treating them as persistent configuration could cause lost diagnostics or stuck reset/interrupt behavior.

Study notes: read this file as a register map, not as normal C logic. Group macros by address block comments first, then by register name. For any driver use, verify both the register address header and this mask header together: this file says which bits mean what, but not where the register lives or when it is safe to write.

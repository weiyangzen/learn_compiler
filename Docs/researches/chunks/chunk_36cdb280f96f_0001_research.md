# Chunk Research: chunk_36cdb280f96f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`
Line range: 1-2612

## Scope

This chunk is the opening slice of the generated AMD VPE 6.1.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_vpe_6_1_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It covers the full `vpe_vpedec` address block, including VPEC global control/status registers and all queue 0-7 bitfield layouts, then enters display pipeline blocks for `VPCNVC`, `VPDSCL`, and the start of `VPCM`. The requested range ends at `VPCM_GAMUT_REMAP_C13_C14`; the rest of the VPCM gamut-remap matrix and later VPCM gamma/color controls are outside this chunk.

Lines 1-2612 contain 2,115 `#define` directives and four visible address-block comments. Every exported constant follows the generated field pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants used by AMDGPU register-field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- Shift constants provide the bit position of a named register field, for example `VPEC_CNTL__TRAP_ENABLE__SHIFT`, `VPEC_QUEUE0_RB_CNTL__RB_SIZE__SHIFT`, `VPCNVC_FORMAT_CONTROL__ALPHA_EN__SHIFT`, and `VPDSCL_MODE__VPDSCL_MODE__SHIFT`.
- Mask constants provide the corresponding bit mask, for example `VPEC_CNTL__RB_PREEMPT_INT_ENABLE_MASK`, `VPEC_QUEUE0_RB_CNTL__RB_VMID_MASK`, `VPCNVC_FORMAT_CONTROL__VPCNVC_UPDATE_PENDING_MASK`, and `VPCM_POST_CSC_CONTROL__VPCM_POST_CSC_MODE_MASK`.
- This file does not define register offsets. Those are supplied by the matching `vpe_6_1_0_offset.h` header through `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` macros.

Major visible register families include:

- VPEC decoder and firmware control: `VPEC_DEC_START`, `VPEC_UCODE_ADDR`, `VPEC_UCODE_DATA`, `VPEC_F32_CNTL`, `VPEC_UCODE_VERSION`, `VPEC_UCODE_CHECKSUM`, and `VPEC_UCODE1_CHECKSUM`.
- VPEC clock, reset, power, and global control: `VPEC_VPEP_CTRL`, `VPEC_CLK_CTRL`, `VPEC_PG_CNTL`, `VPEC_POWER_CNTL`, `VPEC_CNTL`, `VPEC_CNTL1`, `VPEC_CNTL2`, `VPEC_CLOCK_GATING_STATUS`, and `VPEC_VERSION`.
- Scheduling, preemption, and queue policy: process quantum registers, context-switch thresholds, global quantum, watchdog, atomic control, queue reset request, queue status, queue hang status, freeze/preempt fields, and interrupt-enable bits.
- Memory and command transport: memory-request burst control, timestamp capture/data registers, CE control/busy state, relaxed ordering LUT, MC credit control, scratch RAM, ring-buffer fetch offsets, IB/CMDIB fetch offsets, atomic pre-op data, and hole address fields.
- Performance and diagnostics: perf-counter configuration/result/misc/lo/hi registers, CRC control/data, public dummy registers, error/int/status registers, and detailed `VPEC_STATUS*` fields.
- Queue 0-7 repeated blocks: ring-buffer control/schedule/base/read/write pointers, read-pointer writeback address, AQL control, minor pointer update, command-dispatch info, ring preempt, skip count, doorbell and doorbell offset, dummy registers, IB and CMDIB controls/pointers/base/size, CSA address, context status, IB sub-remain, and IB preempt.
- VPCNVC input color/format conversion: surface pixel format, format control, FP bias/scale for RGB channels, color-key control and per-channel ranges, alpha LUT, pre-dealpha, pre-CSC mode/matrix/format, pre-degamma, and pre-realpha.
- VPDSCL scaler and line-buffer controls: coefficient RAM tap select/data, scaler mode, tap counts, boundary and two-tap controls, manual replication factors, horizontal/vertical luma/chroma scale ratios and init phases, overscan, blanking, recout geometry, MPC size, line-buffer format/memory/counter state, and scaler memory power control/status.
- VPCM post-color management start: bypass/update control, post-CSC mode and 3x4 coefficient registers, gamut-remap mode, and the first two gamut-remap coefficient-pair registers.

## Control Flow

There is no runtime control flow in this chunk. Its macros participate in control flow indirectly when C code expands register-field helper macros.

The typical consuming flow is:

1. A VPE 6.1 source file includes `vpe_6_1_0_offset.h` and this shift/mask header.
2. The source computes an MMIO register address from an offset macro such as `regVPEC_QUEUE0_RB_CNTL`.
3. A field helper token-pastes the register and field names to find `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The helper clears, shifts, masks, or extracts the field in a 32-bit register value.
5. The caller writes the updated value to hardware or interprets a read-back/status value.

In the visible direct consumer, `sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c` includes this header and uses `VPEC_QUEUE0_RB_CNTL` fields to program ring-buffer size, privilege, VMID, read-pointer writeback, and ring enable for queue instances. The repeated queue masks in this chunk make that code able to address queue instances by offset while reusing the queue-0 field layout.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data that determine how 32-bit VPE MMIO register values are packed and unpacked.
- Hardware state affected by consumers includes VPE firmware/F32 execution state, clock and power gating, command scheduling, preemption/freeze state, queue enablement, ring/IB/CMDIB pointers, doorbell enable/capture, read-pointer writeback, context save/status, interrupts, performance counters, scaler configuration, color conversion, CSC/gamut state, and memory power controls.
- The repeated queue layouts imply a shared field schema across queues 0-7. Consumers may safely reuse `VPEC_QUEUE0_*` field macros for different queue offsets only when the hardware register layouts are intentionally identical.
- Multiword address and pointer registers are represented as separate low/high fields in adjacent registers, so consumers must combine the offset header and these masks correctly to program 64-bit ring, IB, CMDIB, CSA, and writeback addresses.
- Many status and update-pending masks represent hardware-owned bits. Consumers must distinguish writable control fields from read-only or latch/status fields using external register documentation or existing driver code; this header does not encode access mode.

## Dependencies

- Direct source consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c`, which includes both `vpe/vpe_6_1_0_offset.h` and this header.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_offset.h`; it supplies register offsets such as `regVPEC_QUEUE0_RB_CNTL`, `regVPCNVC_FORMAT_CONTROL`, `regVPDSCL_MODE`, and `regVPCM_POST_CSC_CONTROL`.
- Register access depends on AMDGPU MMIO helpers such as `RREG32`, `WREG32`, and local VPE address helpers such as `vpe_get_reg_offset`.
- Field manipulation depends on AMDGPU token-pasting macros such as `REG_SET_FIELD`, which require the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names in this file.
- Runtime semantics also depend on firmware, queue-management code, ring-buffer allocation/writeback memory, doorbell setup, and hardware documentation outside this generated header.
- Later chunks of this same header define the remainder of VPCM and additional VPE display pipeline blocks; consumers configuring those blocks need the whole file, not just this range.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can silently corrupt MMIO register programming while still compiling.
- Field names are part of the macro API. Renaming, changing capitalization, or changing suffix form can break token-pasting helper macros.
- Masks and shifts must match each other. A mask whose low set bit does not equal the shift value can cause `REG_SET_FIELD`/`REG_GET_FIELD` style helpers to write or read the wrong value.
- Reserved fields are explicitly listed in several registers. Driver code should preserve reserved bits when doing read-modify-write operations unless hardware documentation says otherwise.
- Repeated queue register blocks must remain layout-identical where the driver reuses queue-0 field macros with different queue offsets. Any future per-queue layout divergence would require consumer updates, not just generated header changes.
- Some fields have alignment encoded by shifts and masks, such as doorbell offsets shifted by 2, IB base low addresses shifted by 5, and read-pointer writeback low addresses shifted by 2. Consumers must pass already-normalized values expected by the field helper, not raw byte addresses unless the helper call is designed for that.
- Status, control, interrupt, and write-one/clear-like fields are not distinguished by type in this header. Incorrect consumers can accidentally write status/latch bits or fail to preserve hardware-owned state.
- The include guard opens in this chunk but closes at the end of the full file, so lines 1-2612 are not a standalone complete header.
- This is a generated ASIC register contract. Manual edits are high risk unless backed by a matching hardware-register database change or a documented downstream fix.

## Unresolved Cross-Chunk References

- The requested range ends before `VPCM_GAMUT_REMAP_C21_C22`, the rest of the gamut-remap matrix, VPCM bias and gamma-correction LUT controls, VPDPP top registers, VPMPC/VPMPCC blocks, VPOPP blocks, VPEP global controls, performance monitor blocks, and the closing `#endif`.
- Absolute register addresses cannot be resolved from this chunk alone; they require `vpe_6_1_0_offset.h` and the base/index logic used by VPE consumers.
- Access permissions, reset values, side effects, and field enumerations are not present here. They require hardware documentation, generated register databases, or driver usage patterns.
- `vpe_v6_1.c` only demonstrates direct use of a small subset of VPEC queue fields in this chunk. Uses for VPCNVC, VPDSCL, and VPCM fields may be in other driver paths, generated tables, firmware-facing code, or future consumers outside the searched source range.
- Queue and context scheduling semantics depend on ring/IB management code and firmware behavior outside this header; this chunk only names the bit positions used to program those mechanisms.

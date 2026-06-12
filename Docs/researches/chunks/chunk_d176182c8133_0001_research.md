# Chunk Research: chunk_d176182c8133_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 1-2566

## Scope

This chunk is the opening slice of the generated AMDGPU VCN 3.0.0 shift/mask header. It starts with the AMD permissive license, opens the `_vcn_3_0_0_SH_MASK_HEADER` include guard, and defines register-field bit positions and masks for multiple VCN/UVD/JPEG address blocks.

The visible API surface is data-only C preprocessor content. There are no C functions, structs, enums, inline helpers, executable statements, local variables, or runtime branches. The chunk contains 2,125 `#define` lines: one include-guard macro, 1,068 `__SHIFT` field constants, and 1,056 `_MASK` constants. The 12 extra visible shifts are the final status fields of `UVD_SOFT_RESET`; their masks begin after the requested range.

## APIs And Register Groups

The exported symbols follow the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the mask for the same field.

Visible address blocks and major groups:

- Lines 25-417, `uvd0_mmsch_dec`: MMSCH microcode/SRAM address/data, VF SRAM/DB/context offsets, runstall/reset/interrupt control, VF VMIDs and context/GPCOM addresses, mailbox registers, non-cache window controls, last memory access diagnostics, IOV active function ID, scratch registers, repeated `MMSCH_GPUIOV_*` scheduler command/status/context groups for instances 0-2, VFID FIFO head/tail, NACK status, and VM busy status.
- Lines 418-651, `uvd0_jpegnpdec`: JPEG decode control, ring-buffer base/write/read/size registers, decode counters, SPS/restart timer data, interrupt enable/status, tier controls/status, output-buffer controls, pitch, GFX10 tiling/address configuration, address mode, output coordinates, GPCOM command/data, indexed data access, scratch, and decode soft reset.
- Lines 652-751, `uvd0_uvd_jpeg_enc_dec`: JPEG encode ECS valid-byte, interrupt enable/status, pixel control, restart markers, engine control, scalar destination info, Huffman and quant table control/readback, scaler chroma offsets/pitch, and scratch.
- Lines 752-857, `uvd0_uvd_jpeg_enc_sclk_dec`: JPEG encoder SPS/table sizing/control, memory request control, status, pitch, luma/chroma base registers, GFX10 tiling/address configuration, address mode, GPCOM command/data, table data/index, clock-gating control, scratch, and encoder soft reset.
- Lines 858-975, `uvd0_uvd_jrbc_dec`: JPEG decode JRBC ring and indirect-buffer write/read pointers, control, urgency, reference data, conditional-read timers, soft reset, status, buffer status, preemption command/fence data, ring size, and scratch.
- Lines 976-1093, `uvd0_uvd_jrbc_enc_dec`: encoder-side JRBC equivalents for ring/IB control, urgency, reference data, timers, soft reset, status, preemption, ring size, and scratch.
- Lines 1094-1643, `uvd0_uvd_jmi_dec`: JPEG memory-interface controls for decode, encode, JRBC, EJPEG, scaler, drop controls, memcheck clamping, VMID assignment, safe addresses, latency/performance counters, clean status, many 64-bit BAR low/high pairs for JPEG/JRBC/EJRBC/scaler/atomic paths, preempt VMIDs, swap controls, atomic controls, Huff fence, secondary JPEG2 controls, and JPEG2 prefetch control.
- Lines 1644-1863, `uvd0_uvd_jpeg_common_dec`: JPEG soft-reset status, system interrupt enable/status/ack, memcheck interrupt enable/status/ack, JPEG IOV active function ID, master interrupt enable, IH control, and JRBBM arbitration control.
- Lines 1864-1982, `uvd0_uvd_jpeg_common_sclk_dec`: JPEG clock-gating gate/control/status, common/decoder/second-decoder/encoder memory clock controls, secondary soft reset, and performance-bank configuration/select/count registers.
- Lines 1983-2420, `uvd0_uvd_pg_dec`: UVD power-gating FSM config/status, power status, PG indirect index/data, harvesting, JPEG power status, MC read/write spaces, DPG LMA controls, pause, scratch registers, free counter, VCPU cache BAR and VMID state, register filter, VCPU error-detection/report registers, PF status, firmware version, security violation report, MMSCH and atomic memory spaces, GFX10 address configuration, general-purpose counters, VCLK/DCLK deep-sleep controls, timestamp counter, `VCN_FEATURES`, and GPUIOV status.
- Lines 2421-2566, `uvd0_uvddec`: the start of the core UVD decode block, covering UVD status, encoder pipe busy bitmap, firmware power status, UVD control, and the beginning of `UVD_SOFT_RESET`.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control flow is the opening include guard:

- `#ifndef _vcn_3_0_0_SH_MASK_HEADER`
- `#define _vcn_3_0_0_SH_MASK_HEADER`

The matching `#endif` is outside this chunk. All other visible lines are generated comments or macro definitions.

Downstream control flow is indirect. Driver code includes this header with the matching offset header and expands field names through register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, read/modify/write helpers, and SOC15/MMIO access wrappers. Those consuming paths use these constants to decide which bits to set, clear, poll, or decode during VCN/JPEG initialization, reset, power management, ring setup, interrupt handling, virtualization, and diagnostics.

## State Model

This chunk has no mutable program state. It describes hardware state layouts for memory-mapped VCN/UVD/JPEG registers. State represented by the visible macros includes:

- MMSCH processor run/reset/lock state, microcode/SRAM windows, interrupt bits, VF mailbox and context/GPCOM state, and GPU IOV scheduler command/status context.
- JPEG decode and encode ring-buffer state, indirect-buffer state, preemption fences, engine resets, and interrupt status/ack bits.
- JPEG encoder tables, scalar/image base addresses, pitch/layout controls, and table/indexed data paths.
- JPEG memory-interface address, VMID, BAR, drop, memcheck, latency, atomic, prefetch, clean-status, and swap-control state.
- JPEG common interrupt routing, IH control, master interrupt enable, arbitration, clock-gating, memory-clock control, and performance-bank counters.
- UVD power-gating FSM state, harvested block status, dynamic power-gating local-memory aperture state, VCPU cache and register-filter state, error-detection ranges, security violation reports, firmware version, feature flags, GP counters, and timestamp registers.
- Core UVD decode status and busy/power/reset state at the end of the chunk.

The macros do not encode access permissions or side effects. Consumers must know from hardware documentation and driver context which fields are read-only, write-only, sticky, write-one-to-clear, reset-sensitive, or safe for read-modify-write.

## Dependencies And Integration

The direct compile-time dependency is the C preprocessor. This header does not include other files itself, but consumers normally pair it with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_offset.h`, which supplies the matching register offsets and base-index values.

Direct include sites visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c`

Those consumers include both `vcn_3_0_0_offset.h` and `vcn_3_0_0_sh_mask.h`. The field macros therefore form an ABI-like contract with AMDGPU register access infrastructure. Exact spelling matters because helpers often derive macro names by token pasting from register and field identifiers.

The `L` suffix on mask constants is part of the generated style. Callers still need care around full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`, especially when values are promoted before shifting or masking.

## Risks And Invariants

- Generated register-map fidelity is the main invariant. A single wrong shift or mask can silently program or decode the wrong hardware bit.
- The header has no validation of caller-provided values. Callers must clamp or validate field values before shifting them into masked positions.
- Many groups are repeated by instance or path: `MMSCH_GPUIOV_*_0/1/2`, JRBC decode versus encode, JPEG decode versus encode, repeated 64-bit BAR low/high pairs, scratch registers, and interrupt enable/status/ack triples. Manual edits can introduce subtle inconsistency while still compiling.
- Several fields are status or acknowledgement bits, while nearby fields are controls. Similar names in `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` groups should not be treated as interchangeable write targets.
- `MMSCH_GPUIOV_CMD_CONTROL_*` contains generated field names spelled `FUNCTINO_ID` and `NEXT_FUNCTINO_ID`. These names are part of the macro contract; correcting the spelling locally would break token-based consumers unless all call sites and generated data are changed together.
- The visible shift/mask count is intentionally unbalanced in this slice because line 2566 ends inside `UVD_SOFT_RESET`. The missing masks for `IDCT_VCLK_RESET_STATUS` through `SRE_DCLK_RESET_STATUS` are cross-chunk, not necessarily absent from the file.
- The include guard opens but does not close in this chunk, so the slice is not a standalone compilable header.
- Hardware access semantics, reset values, legal values beyond mask width, and ordering requirements for power/reset/interrupt fields are not documented in this header.

## Unresolved Cross-Chunk References

- The `UVD_SOFT_RESET` register group is cut off at line 2566. The visible chunk includes all its shift macros and masks through `VCPU_VCLK_RESET_STATUS_MASK`; masks for the remaining reset-status fields begin in the next chunk.
- The rest of `uvd0_uvddec` is outside this range, including later core UVD clock-gating, GPCOM, VCPU interrupt, system interrupt, ring-buffer, context, decode surface, scratch, audio ring, and SUVD groups.
- Later address blocks such as VCPU/ECU, MPC, RBC, LMI, context-indirect, and the final include-guard close are outside this chunk.
- Actual register offsets and base-index definitions are outside this `*_sh_mask.h` slice and must be resolved from `vcn_3_0_0_offset.h`.
- Active driver usage of each field depends on `vcn_v3_0.c`, `jpeg_v3_0.c`, and shared AMDGPU register helper code outside this chunk.

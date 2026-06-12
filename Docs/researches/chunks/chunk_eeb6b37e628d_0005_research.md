# Chunk Research: chunk_eeb6b37e628d_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 9809-12294

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header segment. It exports C preprocessor constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`; there are no functions, structs, runtime branches, or data objects. The visible content covers the tail of `DC_PERFMON6`, complete HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon macro blocks for display pipe instances 1 and 2, and the beginning of instance 3 through `HUBPREQ3_DST_DIMENSIONS`.

## Exported API Surface

The only API is macro definitions consumed by AMD display register helper layers. The macros provide bit positions and masks for register fields used by `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated descriptor tables such as `HUBP_SF`, `TF_SF`, and `SRI`.

Visible exported families:

- `DC_PERFMON6_*` at lines 9809-9931: continuation of perf counter control plus `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, low/high readout selectors, and counter value fields.
- `HUBP1_*` at lines 9935-10114: surface format/tiling/viewport fields, request-size configuration, HUBP control/status fields, clock control, virtual memory page config, and DCFCLK/DPPCLK measurement window controls.
- `HUBPREQ1_*` at lines 10115-10527: surface pitch/address/meta-address fields, TMZ/DCC surface control, flip control and flip interrupts, surface in-use tracking, TTU/QoS and VM controls, blank/prefetch/nominal/flip timing parameters, cursor delivery settings, ref-to-pixel frequency, and HUBPREQ memory power control/status.
- `HUBPRET1_*` at lines 10529-10635: HUBPRET crossbar/DET buffer control, memory power control/status, read-line controls/values/status, and interrupt controls/status bits.
- `CURSOR0_1_*` at lines 10637-10747: cursor enable/mode/pitch/chunking, cursor surface address/size/position/hot spot/stereo/destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON7_*` at lines 10749-10884: complete perfmon block for the next perf monitor instance, mirroring the same control/state/value/interrupt fields.
- `HUBP2_*`, `HUBPREQ2_*`, `HUBPRET2_*`, and `CURSOR0_2_*` at lines 10886-11698: instance-2 copies of the HUBP request, return, and cursor fields.
- `DC_PERFMON8_*` at lines 11700-11835: complete perfmon block for the next perf monitor instance.
- `HUBP3_*` at lines 11837-12016: instance-3 HUBP surface/viewport/request/control/clock/measurement fields.
- `HUBPREQ3_*` at lines 12017-12294: start of instance-3 HUBPREQ fields from surface pitch through VM controls and the start of timing geometry, ending at `HUBPREQ3_DST_DIMENSIONS`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time token expansion:

1. DCN 3.0 resource and hardware-object code includes `dcn_3_0_0_offset.h` for register addresses and this header for field shifts/masks.
2. Register-list macros such as `SRI(...)` select the instance address, while field macros such as `HUBP_SF(HUBPREQ0_DCSURF_FLIP_CONTROL, SURFACE_FLIP_TYPE, mask_sh)` paste register/field names into the constants defined here.
3. Runtime helper macros in display code use the populated shift/mask tables to read, write, or update hardware registers.

The repeated instance blocks are intentionally parallel: pipe 1, pipe 2, and pipe 3 expose the same logical fields under different register prefixes so generic HUBP code can be instantiated per pipe.

## State Represented

The chunk describes hardware-visible state rather than software-owned state:

- Surface composition state: pixel format, rotation, mirroring, alpha-plane enable, tiling mode, viewport start/dimension, primary/secondary luma/chroma surface addresses, and meta-surface addresses.
- Memory request and VM state: chunk sizes, PTE/meta grouping, swath heights, VMID, system aperture bounds, L1 TLB enable/mode, VM DMDATA status, in-use and earliest-in-use addresses, and trusted memory zone fields.
- Flip and synchronization state: update locks, flip type, pending state, pending delay/min-time, stereo sync selection, GSL/triple-buffer enable, and flip interrupt status/acknowledge fields.
- Timing and QoS state: TTU watermarks, fixed QoS levels, ramp-disable bits, blank offsets, prefetch ratios, vblank/flip/nominal PTE and metadata timing parameters, and line-delivery timing.
- Power/clock state: HUBP/HUBPREQ/HUBPRET/CURSOR memory power controls and status bits, HUBP clock force/enable states, and DCFCLK/DPPCLK measurement windows.
- Cursor state: cursor mode, address, dimensions, position, hot spot, stereo control, memory power, and DMDATA transfer/QoS/status/software payload fields.
- Performance monitoring state: perf counter event selection, counted value type, run/stop controls, counter states, interrupt status/acks, current value, read selector, and global perfmon control.

## Dependencies and Integration

This header is guarded by `_dcn_3_0_0_SH_MASK_HEADER` near the start of the file. It is paired with `dcn_3_0_0_offset.h`, which supplies `mm...` register addresses and base-index macros. Consumers found in this tree include DCN 3.0 and DCN 3.0.2 resource, IRQ, GPIO, clock manager, and DMUB source files that include both the offset and shift/mask headers.

The most direct integration for this chunk is the DCN HUBP register layer. `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h` builds mask/shift tables from these names using `HUBP_SF(...)`, including fields such as `HUBP0_DCSURF_SURFACE_CONFIG__ALPHA_PLANE_EN`, `HUBPREQ0_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE`, `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_UPDATE_LOCK`, `HUBPRET0_HUBPRET_CONTROL__DET_BUF_PLANE1_BASE_ADDRESS`, and `CURSOR0_0_CURSOR_CONTROL__CURSOR_ENABLE`. The same logical field names are repeated for the visible pipe instances here, allowing instance-specific address macros to bind generic HUBP behavior to pipe 1, 2, or 3.

The perfmon blocks are exported but local display-code searches show limited direct DCN display use of `DC_PERFMON6/7/8` names in this repository subset. They likely remain part of the complete generated ASIC register contract and may be used by diagnostics, debug tooling, or code outside the searched display paths.

## Risks

- Generated macro correctness is critical. A wrong shift or mask silently causes register writes to touch the wrong hardware field, with symptoms such as bad flips, cursor corruption, underflow, VM faults, incorrect power gating, or misleading performance counters.
- Field names must match consumer token-pasting exactly. Renaming or deleting a macro can break builds in generated register tables even if no direct textual function call exists.
- Instance duplication increases drift risk. The `HUBP1`, `HUBP2`, and `HUBP3` blocks should remain structurally aligned unless the hardware spec intentionally differs per instance.
- The line range begins in the middle of `DC_PERFMON6_PERFCOUNTER_CNTL`; the first shift definitions for that register are in the previous chunk, so this report cannot validate the whole `DC_PERFMON6_PERFCOUNTER_CNTL` field set alone.
- The line range ends in the middle of `HUBPREQ3`; later timing/prefetch/nominal/cursor/memory-power fields for instance 3 continue in the next chunk. Whole-instance analysis for `HUBPREQ3` requires that continuation.
- Some masks use all-ones or high-bit values with `L` suffixes. Consumers should treat them as unsigned register masks; signed interpretation in ad hoc code would be risky.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `DC_PERFMON6_PERFCOUNTER_CNTL`, including the register comment and earlier field shift macros before line 9809.
- Previous chunk: likely contains pipe-0 HUBP/HUBPREQ/HUBPRET/CURSOR blocks, which are needed to compare the canonical `HUBP0` names used by `dcn30_hubp.h` with the pipe-1/2/3 blocks visible here.
- Next chunk: continues `HUBPREQ3` after `HUBPREQ3_DST_DIMENSIONS`, including `DST_AFTER_SCALER`, prefetch, vblank, flip, nominal, per-line delivery, cursor settings, and likely HUBPREQ3 memory-power fields.
- Whole-file merge should reconcile this chunk against `dcn_3_0_0_offset.h` to ensure every shift/mask macro has a matching register address macro where consumers expect one.

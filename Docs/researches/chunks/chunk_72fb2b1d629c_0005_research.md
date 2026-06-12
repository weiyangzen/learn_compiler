# Chunk Research: chunk_72fb2b1d629c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 9975-12463

## Scope

This chunk is a generated-style slice of the DCN 3.6.0 shift/mask header. It defines preprocessor constants for register bit positions and bit masks; it has no functions, structs, enums, storage, or executable statements.

The range contains 2,121 `#define` lines. The exported API is the register-field macro convention:

- `<REGISTER>__<FIELD>__SHIFT`: low-bit position for a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The chunk starts inside the `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` field list, then covers the rest of the pipe-1 HUBPREQ timing/status area, pipe-1 HUBPRET, pipe-1 cursor and DMDATA fields, and pipe-1 `DC_PERFMON8`. It then covers pipe 2 from `HUBP2` through `DC_PERFMON9`, and pipe 3 from `HUBP3` through the first half of `HUBPRET3_HUBPRET_INTERRUPT`.

## APIs And Data Defined

Major macro families in this range:

- `HUBPREQ1_*`: tail of pipe-1 VM/TLB, blanking, destination, prefetch, vblank, flip, nominal delivery, per-line delivery, cursor delivery, memory-power, UCLK p-state, and status register field definitions.
- `HUBPRET1_*`: pipe-1 return path control, memory-power, read-line windows, read-line interrupt/status, and read-line value fields.
- `CURSOR0_1_*`: pipe-1 cursor control, surface address, size, position, hot spot, stereo, destination offset, cursor memory-power, DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON8_*`: pipe-1 HUBP performance counter and monitor control, state, counter value, high/low, overflow, interrupt, and accumulator field definitions.
- `HUBP2_*`: pipe-2 surface format, rotation, tiling, primary/secondary viewport, request-size, HUBP control/status, clock gating/status, VM page config, MALL config/status, debug, and measurement-window fields.
- `HUBPREQ2_*`: pipe-2 surface pitch, VMID, primary/secondary surface and meta addresses, surface control, flip control and interrupts, in-use and earliest-in-use addresses, expansion mode, TTU/QoS, VM aperture and TLB control, delivery timing, memory-power, UCLK p-state, and status fields.
- `HUBPRET2_*`, `CURSOR0_2_*`, and `DC_PERFMON9_*`: pipe-2 equivalents of the pipe-1 return path, cursor/DMDATA, and performance monitor blocks.
- `HUBP3_*`: pipe-3 equivalents for HUBP surface setup, request sizing, control, clocks, VM page config, MALL, debug, and measurement/status fields.
- `HUBPREQ3_*`: pipe-3 equivalents for HUBPREQ surface, address, flip, TTU/QoS, VM/TLB, delivery timing, memory-power, UCLK p-state, and status fields.
- `HUBPRET3_*`: starts pipe-3 HUBPRET control, memory-power, read-line controls/windows, and the shift half of `HUBPRET3_HUBPRET_INTERRUPT`.

Many field sets are exact per-pipe replicas. For example, pipe 2 and pipe 3 both define `DCSURF_SURFACE_CONFIG` fields for `SURFACE_PIXEL_FORMAT`, `ROTATION_ANGLE`, `H_MIRROR_EN`, and `ALPHA_PLANE_EN`, and both define `HUBPREQ*_HUBPREQ_STATUS_REG2` fields for self-refresh, p-state allowance, vblank, enable, recovery/flush, and flip-active status.

## Control Flow

There is no runtime control flow in this chunk. There are also no preprocessor conditionals in the requested range.

The only ordering is register-map order:

1. Finish the already-open pipe-1 HUBPREQ block.
2. Define pipe-1 HUBPRET, cursor/DMDATA, and HUBP perfmon masks.
3. Define complete pipe-2 HUBP, HUBPREQ, HUBPRET, cursor/DMDATA, and HUBP perfmon masks.
4. Define pipe-3 HUBP and HUBPREQ masks.
5. Start pipe-3 HUBPRET masks and stop inside its interrupt register.

Runtime sequencing, polling, locking, interrupt handling, and register programming decisions live in the AMD display driver consumers that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver state, or take locks.

The constants indirectly control hardware state when paired with register offsets and used by register helper macros. Relevant hardware state surfaces include:

- Surface layout and fetch setup: pixel format, rotation, mirroring, tiling, viewport, pitch, meta pitch, DCC, TMZ, VMID, surface addresses, meta-surface addresses, and in-use address readback.
- Flip and update state: update locks, flip type, pending delay/min time, GSL, triple buffering, flip interrupt masks/types/clears/status, and stereo sync selection.
- Memory-request timing: blank offsets, prefetch ratios, vblank/flip/nominal PTE/meta/VM timing, per-line delivery, cursor request timing, and ref-clock-to-pixel-clock conversion.
- Virtual memory and memory power: system aperture bounds, L1 TLB control, DPTE/MPTE/meta/PDE memory-power control/status, VM page group sizing, and UCLK p-state force bits.
- Pipeline health and power behavior: no-outstanding-request flags, soft reset, blanking state, VTG selection, timeout and underflow status/clear, self-refresh and p-state allowance status, MALL usage, and sub-viewport MALL activity.
- Cursor and DMDATA: cursor enable/mode/pitch/position/address/hot spot/stereo behavior, cursor memory-power, DMDATA VM timing/status, software data, QoS, and address fields.
- HUBPRET read-line interrupts: read-line windows, vblank/read-line interrupt masks/types/clear/status, and current/snapshot read-line values.
- Performance monitoring: counter event selection, run/stop/restart/interrupt control, counter state, overflow, elapsed counters, accumulated values, and high/low counter reads for `DC_PERFMON8` and `DC_PERFMON9`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` supplies the matching `reg*` register offsets and `_BASE_IDX` macros, such as `regHUBP2_DCSURF_SURFACE_CONFIG`, `regHUBPREQ2_DCSURF_SURFACE_PITCH`, `regHUBP3_DCSURF_SURFACE_CONFIG`, and `regHUBPREQ3_DCSURF_SURFACE_PITCH`.
- DCN 3.6 display code includes this header from `display/dc/resource/dcn36/dcn36_resource.c`, `display/dc/irq/dcn36/irq_service_dcn36.c`, and `display/dmub/src/dmub_dcn36.c`.
- AMD display register helper macros depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern to construct register writes and reads from generated register lists.
- Runtime users also need hardware semantics outside this file: which fields are read-only, write-one-to-clear, latched, double-buffered, reserved, or constrained by sequencing.
- The repeated pipe instances must remain synchronized with the hardware register database and corresponding offset header. This header only describes bit positions inside registers, not register addresses.

## Risks And Invariants

- Boundary risk: the first lines are the tail of `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`; earlier fields such as the register comment and initial shift definitions are before line 9975.
- Boundary risk: the chunk ends at `HUBPRET3_HUBPRET_INTERRUPT__PIPE_READ_LINE1_INT_STATUS__SHIFT`; the corresponding `*_MASK` definitions for this same register start immediately after line 12463.
- The shift/mask pairs are intended to be used together. A field with only a visible shift or only a visible mask at a chunk boundary is incomplete for code generation or verification.
- Pipe 1, pipe 2, and pipe 3 blocks are highly repetitive. Copy or generator mistakes are easy to miss because most differences are instance numbers and register names.
- Some field names themselves include `MASK`, producing macros like `*_INT_MASK_MASK` or `SURFACE_GSL_MASK_MASK`. These are normal generated names and should not be simplified by hand.
- Several fields look like status or clear bits by name, for example `*_STATUS`, `*_CLEAR`, `*_UNDERFLOW_CLEAR`, and `*_INT_STATUS`. The mask header does not encode access type; treating them as ordinary read/write fields without hardware docs or consumer context can create interrupt or status handling bugs.
- Surface address high fields expose only low 16 bits, while VMID fields occupy high nibbles in related readback registers. Consumers must combine low/high/mode fields exactly as expected by the hardware.
- The generated spelling `SURFACE_INUSE_RAED_NO_LATCH` appears in pipe 2 and pipe 3 flip-control fields. It should be treated as an externally generated ABI name unless the hardware database changes.
- Global C macro namespace means incompatible ASIC shift/mask headers should not be included together without guarding against duplicate register-field macro names.

## Unresolved Cross-Chunk References

- The beginning of the pipe-1 HUBPREQ block, including the comment and first fields for `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`, is before this chunk.
- Complete pipe-0 and earlier pipe-1 definitions are outside this range; this chunk cannot prove whether pipe 1 mirrors earlier instances exactly.
- The mask half of `HUBPRET3_HUBPRET_INTERRUPT` and the rest of pipe-3 HUBPRET read-line status/value fields continue after line 12463.
- Pipe-3 cursor/DMDATA and perfmon definitions are not in this chunk; they likely follow the rest of pipe-3 HUBPRET in later lines.
- Register offsets and base indices are in `dcn_3_6_0_offset.h`, not in this shift/mask chunk.
- Actual register access ordering, interrupt source mapping, and field access permissions are defined by consumer code and hardware documentation, not by this macro-only slice.

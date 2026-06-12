# Chunk Research: chunk_08003a4d310a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 12421-14932

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only; there are no functions, types, runtime branches, or local storage. The visible API is the macro naming contract used by AMD display register helpers: `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<INSTANCE>_<REGISTER>__<FIELD>_MASK`.

The range starts in the tail of `CM1_CM_GAMCOR_RAMB_REGION_32_33`, containing only the final mask definitions for gamma-correction RAMB regions 32 and 33. It ends inside `OTG0_OTG_GLOBAL_SYNC_STATUS`, after the `VUPDATE_INT_STATUS__SHIFT` macro and before the remaining global-sync shifts and masks.

## APIs And Data Defined

- Defines 2,127 macros total: 1,067 `__SHIFT` macros and 1,060 `_MASK` macros. The imbalance is expected from chunk boundaries: the first lines are mask-only tail definitions and the final block is shift-only partial content.
- Covers 349 generated comment lines, including register comments and address-block markers.
- Continues `CM1` color-management macros for blend-gamma (`CM_BLNDGAM`) control, LUT indexing/data/control, RAMA/RAMB start/end/offset fields, and repeated region-pair descriptors for regions 0-33. Region-pair descriptors pack LUT offsets and segment counts for two regions per register.
- Defines `CM1` HDR multiplier, memory power control/status, dealpha, coefficient format, shaper control, shaper offsets/scales, shaper LUT access, shaper RAMA/RAMB start/end/region fields, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offsets, and test-debug index/data macros.
- Defines `DC_PERFMON8` and `DC_PERFMON9` performance-monitor macros for counter control, counter state, perfmon enable/mode, current-value interrupt status/clear/ack fields, and high/low count registers.
- Defines OPP formatter/output blocks for instances 0 and 1: `FMT0`/`FMT1` clamp, dynamic expansion, format control, bit-depth/dither controls, 4:2:0 memory mapping, 4:2:2 control; `DPG0`/`DPG1` test-pattern generator controls, ramp, dimensions, colors, offsets, and status; `OPPBUF0`/`OPPBUF1` buffering and 3D parameters; `OPP_PIPE0`/`OPP_PIPE1` pipe control; and `OPP_PIPE_CRC0`/`OPP_PIPE_CRC1` CRC control/mask/result macros.
- Defines OPP top-level and DSC remap macros: `OPP_TOP_CLK_CONTROL`, `OPP_ABM_CONTROL`, and `DSCRM0`/`DSCRM1` DSC forward configuration.
- Defines ODM input macros for `ODM0` and `ODM1`: global control, data-source select, data-format control, bytes per pixel, width control, input clock control, memory config, and spare register fields.
- Starts the `OTG0` timing-generator block, covering horizontal/vertical totals and syncs, vertical-total min/max/mid/control, interrupt status, triggers A/B, force-count, flow control, stereo control/status, pixel readback, position/frame counters, update lock, double buffering, master enable, blank color, vertical interrupts 0-2, CRC windows/data/signature masks, static screen control, 3D structure control, GSL vsync gap, master update mode, clock control, vstartup/vupdate/vready params, and the beginning of global sync status.

## Control Flow

There is no direct control flow in this chunk. At runtime these constants are consumed by AMDGPU DC register-access helpers and generated register tables. The implicit flow is:

1. Driver code selects the DCN 3.0.3 register definitions for the active ASIC.
2. Higher-level display code computes field values for color management, formatter/output, ODM, OTG, CRC, interrupts, or performance monitoring.
3. Register helpers combine companion register offsets with this chunk's shifts and masks to write or read MMIO fields.
4. Hardware state changes in the display pipeline according to those packed register writes, or status is decoded from register reads.

## State And Data Effects

- The header declares no variables and mutates no software state.
- Constants indirectly affect hardware state. Wrong masks or shifts can silently program the wrong bit positions while still compiling.
- `CM1` macros represent color pipeline state: blend-gamma curves, shaper curves, 3D LUT data, HDR scaling, alpha handling, coefficient formats, and memory power controls.
- `FMT`, `DPG`, `OPPBUF`, `OPP_PIPE`, `DSCRM`, and `ODM` macros represent output-pixel formatting, test pattern generation, buffering, DSC forwarding, output stream composition, CRC capture, and pipe-top clock behavior.
- `OTG0` macros represent timing-generator state: scan timings, trigger events, stereo/interlace behavior, vertical interrupts, CRC windows, blank color, static-screen detection, global sync, clock/reset, and update locking.
- Several fields are status, clear, ack, pending, busy, force, override, or enable bits. Consumers must preserve hardware-specific read/write semantics that are not encoded in the macro names alone.

## Dependencies

- Depends on companion DCN 3.0.3 register-offset headers that define the MMIO addresses matching these register names.
- Depends on AMDGPU DC register helper macros that expect paired shift/mask symbols and the generated naming convention used here.
- Depends on hardware register database generation; this file does not validate access type, legal enum values, reset values, or field dependencies.
- Depends on higher-level DC color-management code for interpreting blend-gamma, shaper, and 3D LUT formats and legal programming sequences.
- Depends on OPP/ODM/OTG driver code for sequencing clock/reset, update locks, timing changes, CRC capture, vertical interrupts, and performance-monitor setup.

## Risks And Invariants

- Manual edits are high risk because this is hardware ABI data. A one-bit mask or shift error can compile cleanly and corrupt display programming.
- Most complete register fields should have a matched `__SHIFT` and `_MASK`; apparent mismatches in this chunk come from line-range boundaries, not necessarily from the full file.
- Repeated instance blocks such as `FMT0`/`FMT1`, `DPG0`/`DPG1`, `OPPBUF0`/`OPPBUF1`, `ODM0`/`ODM1`, and `DSCRM0`/`DSCRM1` must remain synchronized unless the ASIC register database intentionally diverges them.
- Region-pair LUT macros encode paired offsets and segment counts in one register. Mixing region numbers, RAMA/RAMB halves, or RGB channel fields can corrupt gamma/shaper curve programming.
- Interrupt and event fields in `OTG0` and `DC_PERFMON*` are behaviorally sensitive. Incorrect clear/ack/status masks can drop events, leave interrupts asserted, or report stale timing/performance state.
- Power, clock, reset, and memory-control fields are sensitive to ordering. The masks alone do not encode required wait loops, busy checks, or safe update windows.
- Several masks use high bits of 32-bit registers, including CRC pending bits and control/status fields. Consumers should use unsigned-width-safe bit operations.

## Unresolved Cross-Chunk References

- Lines before 12421 contain the start of `CM1_CM_GAMCOR_RAMB_REGION_32_33`, including its comment and shift definitions.
- Lines after 14932 contain the rest of `OTG0_OTG_GLOBAL_SYNC_STATUS`, including additional global-sync shift fields and the mask definitions for the register.
- Companion address/offset definitions are outside this chunk and likely in related generated DCN 3.0.3 register headers.
- Exact call sites and programming sequences for CM1 LUT loading, OPP/FMT setup, ODM routing, OTG timing updates, CRC capture, vertical interrupts, and perfmon operation are outside this chunk.
- Legal values for mode/select fields, LUT formats, bit-depth modes, dither controls, data-source selectors, stereo/interlace modes, interrupt types, CRC selectors, and timing modes are not defined here and must be resolved from hardware documentation or higher-level driver enums.

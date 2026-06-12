# Chunk Research: chunk_a58ebfe73a2d_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 25004-27625

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks, not executable code. The visible range contains 2,101 `#define` lines across 34 visible address-block markers and 419 register comment markers.

The range starts in the middle of `ABM0_DC_ABM1_HG_MISC_CTRL`, after that register's shift definitions and first masks, then covers the rest of ABM0 adaptive backlight histogram/luma state. It continues through complete ABM1, ABM2, and ABM3 display backlight/histogram/luma blocks, OPP display generator/pixel formatter/buffer/pipe CRC blocks for instances 0-3, DSCRM forwarding blocks, OPP top clock control, a DC perfmon block, ODM0-ODM3 OPTC input blocks, and the beginning of OTG0 timing. It ends in the middle of `OTG0_OTG_TRIGA_CNTL`, after `OTG_TRIGA_SOURCE_SELECT_MASK`; the remaining masks for that register are outside this chunk.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants encode bit positions and masks for MMIO register fields. They are paired with offset macros from the matching `dcn_3_6_0_offset.h` header by AMD display register-table and update macros.
- ABM-related definitions include PWM ambient/user/target/current/final/minimum level fields, ABM enable and automatic update controls, grouped register locks, ACE coefficient/threshold controls, HGLS read-progress flags, histogram/luma statistics, sample-rate counters, histogram result registers 1-24, and master locks.
- OPP definitions cover DPG ramp/test-pattern controls, dimensions and color fields, OPP pipe CRC result registers, FMT clamp/dynamic expansion/control/bit-depth/dither seed/map420/422 fields, OPPBUF memory and 3D parameters, OPP pipe enable/status fields, and OPP pipe CRC control/mask fields.
- DSCRM definitions expose DSC forward configuration fields for instances 0-3.
- `OPP_TOP_CLK_CONTROL` exposes clock gate/enable/on/status style fields for OPP top-level clocking.
- `DC_PERFMON16_*` definitions expose counter enable/reset/start/stop/clear controls, counter source selectors, state, value-mask, threshold, occurrence/clear/ack/mask flags, mode, and low/high counter values.
- ODM0-ODM3 `OPTC_*` definitions expose soft reset, underflow interrupt/status/clear/current flags, double-buffer pending, segment source selection, data format and DSC mode, DSC bytes per pixel, segment/slice width, input clock controls, memory selection/status, spare register bits, and underflow threshold fields.
- OTG0 definitions visible here expose horizontal and vertical total/blank/sync timing fields, sync polarity/mode controls, dynamic refresh/vtotal event controls, vtotal interrupt flags, nominal vsync interrupt clear, and the initial part of trigger A control.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time metadata consumed by display driver code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. DCN 3.6.0 code includes this header with the matching offset header.
2. Register-list macros paste a register and field name into `*_SHIFT` and `*_MASK` macro names.
3. MMIO helper macros use the mask and shift to compose field values, extract readback fields, or perform read-modify-write updates.
4. Hardware state changes happen only when external C code uses these constants against the corresponding register offsets.

Because this file is data-only, this chunk influences behavior indirectly. Incorrect masks or shifts would make otherwise valid control paths program the wrong bitfields for backlight, histogram collection, output pixel formatting, DSC forwarding, ODM routing, perf counters, or OTG timing.

## State And Data Effects

- The chunk itself has no mutable state, functions, storage duration objects, or side effects.
- The constants describe hardware state fields for several display pipeline components.
- ABM state includes backlight PWM levels, automatic brightness controls, lock/update-pending bits, ambient/user/target/current/final duty-cycle data, luma statistics, histogram bins/results, and sampled-frame counters.
- OPP/FMT/DPG/OPPBUF state includes test pattern generation, output formatting, clamp and dithering controls, CRC controls/results, output pipe enable/status, buffer configuration, 3D formatting parameters, and clocking status.
- DSCRM and ODM state includes DSC forwarding, segment routing, DSC data formatting, input clock enable/status, memory selection/status, and underflow status/interrupt handling.
- OTG0 state visible here includes timing totals and blank/sync windows, vertical-total min/max/mid behavior used for dynamic refresh, interrupt status/clear bits, and trigger-A source/polarity/status configuration.

## Dependencies

- This header depends on C preprocessor inclusion only; it has no direct `#include` or type dependency in this chunk.
- It is intended to be used with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, which supplies the corresponding register offsets.
- Consumers are AMDGPU DCN display code that builds register tables and calls register access helpers for ABM, OPP, FMT, OPPBUF, OPP pipe CRC, DSCRM, OPP top clock, DC perfmon, ODM/OPTC, and OTG programming.
- The numeric field contracts depend on the ASIC register specification or generator that produced `dcn_3_6_0_sh_mask.h`; that generator/source database is not visible in this chunk.
- Token-pasting consumers depend on exact macro spelling, including instance prefixes such as `ABM1`, `DPG2`, `FMT3`, `ODM0`, and `OTG0`, and field suffixes such as `__SHIFT` and `_MASK`.

## Risks And Invariants

- The main invariant is exact hardware register-map fidelity. A one-bit error in a shift or mask can silently program or read the wrong hardware field.
- Shift/mask pairs must remain consistent. For example, multi-bit fields such as frame counts, segment selectors, FMT bit-depth controls, ODM segment source selectors, and OTG timing values require masks that align with their shift positions.
- Instance-numbered blocks are intentionally repetitive. ABM1-ABM3, DPG/FMT/OPPBUF/OPP pipe/CRC instances 0-3, DSCRM0-3, and ODM0-3 share common field layouts but must keep distinct register prefixes.
- Full-width masks such as `0xFFFFFFFFL` are valid for result, spare, counter, or value fields and should not be treated as suspicious just because they cover the whole register.
- Lock, update-pending, clear, ack, and interrupt-mask fields often occupy high bits. Consumers may depend on write-one-to-clear or double-buffer behavior defined by hardware, so mechanical renaming or field merging is risky.
- This requested range is not standalone: it starts and ends mid-register. Any chunk-local validation must account for missing companion shift/mask definitions at both boundaries.
- The file appears generated. Manual edits risk drifting from the authoritative ASIC register source and can break many token-pasting register tables at compile time.

## Unresolved Cross-Chunk References

- Lines before 25004 contain the beginning of `ABM0_DC_ABM1_HG_MISC_CTRL`, including its comment, shift definitions, and earlier masks. This chunk only includes the final two masks for that register.
- Lines after 27625 contain the remaining masks for `OTG0_OTG_TRIGA_CNTL`, followed by `OTG0_OTG_TRIGA_MANUAL_TRIG`, `OTG0_OTG_TRIGB_CNTL`, and the rest of the OTG0 register field definitions.
- The matching offset definitions in `dcn_3_6_0_offset.h` are outside this chunk, so absolute MMIO register addresses cannot be derived here.
- The consuming C files and register table macros are outside this range; this chunk does not show which fields are actively used by the driver for DCN 3.6.0.
- Hardware semantics such as reset values, read-only versus write-only fields, write-one-to-clear behavior, and timing constraints are not encoded in these shift/mask macros and must be resolved from adjacent driver code or the ASIC register specification.

# Chunk Research: chunk_3b7c020ed295_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 17447-19958

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for bit-field shifts and bit masks, not executable code. There are no functions, structs, enums, storage objects, conditional compilation blocks, or include-guard logic in this range.

The range contains 2,115 `#define` lines: 1,058 `__SHIFT` definitions and 1,057 `_MASK` definitions. It starts with the final three mask definitions for `CM1_CM_COEF_FORMAT`, continues through the end of the DPP1 color-management tail, covers DPP1 top/perfmon blocks, covers DPP2 CNVC, cursor, scaler, and color-management blocks, and ends partway through `CM2_CM_SHAPER_RAMB_REGION_12_13`.

## APIs And Data Defined

The exported API is the macro naming convention used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field inside a 32-bit MMIO register value.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field before or after shifting.

Major visible register families:

- `CM1_CM_*` tail: shaper control, shaper offsets/scales, shaper LUT index/data/write selection, shaper RAM A/B region programming for regions 0-33, shaper and HDR 3DLUT memory power control/status, 3DLUT mode/index/data/read-write controls, 3DLUT output normalization/offset/scale, and CM test/debug index/data.
- `DPP_TOP1_*`: DPP1 clock enables/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, CRC value readback/control fields, and host-read rate control.
- `DC_PERFMON12_*`: DPP1 perfmon counter control, run/stop/count-off selection, per-counter state fields for counters 0-7, perfmon global control, counter interrupt status/ack bits, and high/low counter readback fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 converter surface format, format expansion/bypass/crossbar/update-pending controls, FP bias/scale, color keyer low/high channels, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrix A/B coefficients, pre-degam, cursor enable/mode/update-pending/color/scale-bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM tap/data access, scaler mode/taps/2-tap sharpness, manual replicate factors, horizontal/vertical luma/chroma scale ratios and initial phases, black color, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer data/memory status, scaler memory power controls/status, and OBUF controls/memory power.
- `CM2_CM_*`: DPP2 color-management control; post-CSC and gamut-remap matrix A/B coefficient fields; bias fields; gamma correction (`GAMCOR`) and blend gamma (`BLNDGAM`) controls, LUT access, RAM A/B start/slope/base/end/offset/region programming for regions 0-33; HDR multiplier; memory power status/control; dealpha; coefficient format; and shaper controls, LUT access, RAM A regions 0-33, and partial RAM B regions 0-13.

The repeated LUT region registers use a consistent packed layout. Region pair registers store even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. Start/end control registers are repeated per color channel `B`, `G`, and `R`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated register-map order:

1. Finish an already-open `CM1_CM_COEF_FORMAT` register definition.
2. Define the remaining DPP1 CM shaper, shaper memory power, 3DLUT, and test/debug field macros.
3. Enter DPP1 top and perfmon address blocks.
4. Enter DPP2 CNVC config, cursor, DSCL, and CM address blocks.
5. Define DPP2 CM matrix, LUT, memory-power, dealpha, coefficient-format, and shaper fields.
6. Stop in the middle of the DPP2 CM shaper RAMB region definitions.

Runtime sequencing, polling, double-buffering behavior, and lock ordering are all in consumers that include this header and pair these field constants with register offsets.

## State And Data Effects

This header slice has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, or synchronize with locks.

The constants indirectly affect hardware when used by register read/modify/write helpers. Incorrect values in this chunk would alter bit packing for:

- DPP1/DPP2 color pipeline programming, including CSC matrices, gamut remap, bias, gamma correction, blend gamma, shaper LUTs, 3DLUT, HDR multiplier, dealpha, and coefficient format.
- DPP2 format conversion, cursor formatting, scaling, line-buffer partitioning, overscan, blanking/recout geometry, and OBUF behavior.
- DPP1 DPP top clock gating, resets, CRC capture, host-read throttling, and perfmon counter/interrupt operation.
- Memory power controls and status interpretation for CM, shaper, 3DLUT, DSCL LUT/LB, and OBUF memories.

Because this is a shift/mask header, it depends on matching offset definitions elsewhere. A correct mask applied to the wrong register offset, or a correct offset paired with a wrong mask, would still produce invalid hardware programming.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the corresponding MMIO register offset macros for the register names in this file.
- AMD display register helper macros consume the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming scheme to build bitfield operations.
- DCN 3.1.2 display code and generated register tables include this header with matching offsets to program DPP, CNVC, DSCL, CM, and perfmon blocks.
- The repeated instance prefixes matter: `CM1`/`DPP_TOP1`/`DC_PERFMON12` refer to DPP instance 1 surfaces, while `CNVC_CFG2`/`CNVC_CUR2`/`DSCL2`/`CM2` refer to DPP instance 2 surfaces.
- Hardware register database generation is an external dependency. The source tree shows the generated constants, but this chunk alone cannot prove that fields match silicon documentation.

## Risks And Invariants

- Boundary risk: lines 17447-17449 are only the mask half of `CM1_CM_COEF_FORMAT`; the matching `__SHIFT` definitions are immediately before this chunk.
- Boundary risk: line 19958 ends after `CM2_CM_SHAPER_RAMB_REGION_12_13__CM_SHAPER_RAMB_EXP_REGION13_NUM_SEGMENTS__SHIFT`; the four matching masks for `CM2_CM_SHAPER_RAMB_REGION_12_13` and later RAMB region definitions are after this chunk.
- The one-to-one pairing between each `__SHIFT` and its `_MASK` is a generated-header invariant. The total count is off by one in this range because both edges split register definitions.
- Many field groups are highly repetitive across RAM A/B, color channels, region pairs, and DPP instances. Copy or generation errors can be hard to spot because names and masks differ only by instance, channel, RAM bank, or region number.
- Several registers expose pending/current state fields, such as CM mode current fields, update-pending bits, perfmon active/status bits, and memory power status fields. Consumers must preserve read-only/status semantics; the header does not encode access type.
- Memory power force/disable fields and soft-reset fields can affect hardware availability. Wrong masks or shifts could power down memories, misread power state, or reset unrelated DPP subblocks.
- LUT programming fields include index/data/write-enable/color-select/host-select controls. Wrong field packing can corrupt gamma, blend, shaper, or 3DLUT contents rather than failing obviously.
- Matrix and bias fields are packed 16-bit or 19-bit fixed-point values. Consumers must use the correct coefficient format fields; this header does not describe signedness, fixed-point interpretation, or legal value ranges.
- Macro namespace is global after inclusion. Including mismatched ASIC-family shift/mask headers with the same register macro names can produce duplicate definitions or silently use the wrong field layout.

## Unresolved Cross-Chunk References

- The beginning of `CM1_CM_COEF_FORMAT`, including `CM_BIAS_FORMAT__SHIFT`, `CM_POST_CSC_COEF_FORMAT__SHIFT`, and `CM_GAMUT_REMAP_COEF_FORMAT__SHIFT`, is before this chunk.
- Earlier DPP1 CM definitions before `CM1_CM_COEF_FORMAT` are outside this range, including the preceding CM1 post-CSC, gamut-remap, gamma, and blend-gamma blocks.
- The rest of `CM2_CM_SHAPER_RAMB_REGION_12_13` follows this chunk, beginning with masks for regions 12 and 13, followed by later RAMB region pairs.
- File-level license text, include guard, earlier address blocks, later address blocks, and final `#endif` are outside the requested range.
- Register offsets and base-index selection for every visible register name must be resolved through the matching DCN 3.1.2 offset header.
- Access type, reset values, legal enum values, polling requirements, and sequencing constraints are not represented in this macro-only slice and require consumer code or hardware documentation.

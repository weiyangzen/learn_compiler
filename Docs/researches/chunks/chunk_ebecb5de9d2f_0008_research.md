# Chunk Research: chunk_ebecb5de9d2f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 17358-19874

## Scope

This chunk is a generated AMD DCN 2.0 register field shift/mask header segment. It contains no C functions, structs, runtime branches, or executable control flow. Its externally visible API is a set of preprocessor constants that describe bit positions and masks for memory-mapped display-pipeline registers.

The line range starts inside `CM0_CM_SHAPER_RAMB_REGION_12_13` and ends inside `DSCL2_DSCL_MEM_PWR_CTRL`, so both chunk boundaries are partial register definitions. Complete context for those two registers is in adjacent chunks.

Major address blocks visible in this chunk:

- Tail of DPP0 color-management (`CM0`) shaper RAMB region, memory power, 3D LUT, output offset/scale, and test-debug masks.
- `dce_dc_dpp0_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON13` performance counter and monitor masks.
- DPP1 top, CNVC config, CNVC cursor, DSCL, CM, and `DC_PERFMON14` blocks.
- DPP2 top, CNVC config, CNVC cursor, and the beginning of DSCL masks.

## APIs

The API surface is macro-only. The macros follow the generated AMD register-field naming scheme:

- `REGISTER__FIELD__SHIFT` gives the bit offset for packing or extracting a register field.
- `REGISTER__FIELD_MASK` gives the field mask in the 32-bit register value.

Important prefix groups in this chunk:

- `CM0_` covers the tail of DPP0 color-management state, especially shaper RAMB and 3D LUT programming.
- `DC_PERFMON13_` and `DC_PERFMON14_` cover DPP0 and DPP1 display performance monitor instances visible in this file ordering.
- `DPP_TOP1_` and `DPP_TOP2_` cover DPP instance clock gate, soft reset, CRC, and host-read control fields.
- `CNVC_CFG1_`, `CNVC_CUR1_`, `CNVC_CFG2_`, and `CNVC_CUR2_` cover converter pixel format, format control, fixed-point scale/bias, color keying, alpha LUT, and cursor control/color fields.
- `DSCL1_` and `DSCL2_` cover scaler coefficient RAM, tap/filter controls, ratios, init phases, overscan, output sizes, line-buffer partitions, counters, and memory power fields.
- `CM1_` is the largest group in the chunk and covers DPP1 color-management matrices, gamut remap, bias, degamma, blend gamma, shaper, 3D LUT, memory power, and debug fields.

These constants are intended to be paired with register address macros from companion generated headers and used through AMDGPU display register access helpers. The chunk itself does not provide register offsets, enum values, helper functions, or programming sequences.

## Control Flow

There is no executable control flow. The logical order is the hardware/register-generation order:

1. Finish DPP0 `CM0` shaper RAMB region and 3D LUT field definitions.
2. Define DPP0 perfmon instance `DC_PERFMON13`.
3. Define DPP1 top-level, CNVC, cursor, scaler, and color-management fields.
4. Define DPP1 perfmon instance `DC_PERFMON14`.
5. Start DPP2 top-level, CNVC, cursor, and scaler fields.

Within most register comments, shift macros appear before corresponding mask macros. Repeated indexed families, such as RAM region pairs and matrix coefficient pairs, use the same bit layout across many registers.

## State

The represented state is hardware register state, not C program state. Visible state categories include:

- DPP top state: clock enable/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, DPP CRC values/control, and host-read throttling.
- Converter state: surface pixel format, format expansion/conversion, alpha enable, bypass alignment, positive clamp, update pending status, fixed-point bias/scale, color key thresholds, and alpha 2-bit LUT entries.
- Cursor state: enable, expansion, pixel inversion, ROM mode, cursor mode, pixel-alpha modulation, update pending status, cursor colors, and cursor floating-point scale/bias.
- Scaler state: coefficient RAM tap selection/data, scaler mode, tap counts, boundary behavior, 2-tap hardcoded/sharpen controls, manual replication, horizontal/vertical ratios and initial phases for luma/chroma/bottom fields, overscan, OTG blank ranges, recout/MPC sizes, line-buffer format, line-buffer partitions, counters, DSCL memory power, OBUF behavior, and OBUF memory power.
- Color-management state: bypass/update pending, input CSC and alternate input CSC coefficient matrices, gamut remap and alternate gamut remap matrices, bias, degamma LUT mode/index/data/write controls, degamma RAMA/RAMB regions, blend gamma RAMA/RAMB regions, shaper RAMA/RAMB regions, 3D LUT mode/index/data/read-write controls, output normalization/offset/scale, memory power controls/status, and test debug index/data.
- Perfmon state: event selection, counted-value selection, increment/run enable modes, hardware stop/count-off selection, restart and interrupt enable bits, active status, per-counter state selectors, perfmon report count and count-off interrupt status/ack bits, counter-value high/low fragments, and per-counter interrupt status/ack bits.

State transitions such as reset, update pending, interrupt acknowledgement, memory power forcing/disable, LUT write enable, and perfmon run/stop are only represented by masks. Their timing, ordering, and side effects are defined by the hardware and by driver code outside this header.

## Dependencies

- Companion DCN 2.0 register address headers are required to map these field masks to MMIO offsets.
- AMDGPU display register helpers depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming contract.
- Hardware-generated register metadata or DCN 2.0 documentation is needed for semantic values of multi-bit fields such as pixel formats, LUT modes, CSC modes, scaler modes, tap counts, memory power states, CRC selections, and perfmon events.
- Adjacent chunks in this same oversized header supply the missing starts/ends of partial register definitions and neighboring instance families.
- Higher-level DRM/AMDGPU display code supplies locking, pipe selection, register write ordering, double-buffer update rules, and interrupt clearing behavior.

## Risks And Edge Cases

- The chunk starts after the first two shift macros for `CM0_CM_SHAPER_RAMB_REGION_12_13`; the `REGION12` shift definitions and register comment are outside this range.
- The chunk ends after the `DSCL2_DSCL_MEM_PWR_CTRL` shifts through `LB_G4_MEM_PWR_DIS`; remaining `DSCL2_DSCL_MEM_PWR_CTRL` shifts and all masks are outside this range.
- Many generated names include repeated suffixes such as `_MASK_MASK` because the hardware field name itself contains `MASK`. Renaming these would break generated call-site expectations.
- The constants use `L`-suffixed integer literals and are intended for 32-bit register fields. Callers must preserve width and signedness expectations when shifting or combining values.
- Multi-bit masks accept many numeric values that may not be valid hardware enum values. This header does not validate those values.
- The pipe-instance prefixes are visually repetitive. Accidentally mixing `CM0`, `CM1`, `DSCL1`, `DSCL2`, `DPP_TOP1`, or `DPP_TOP2` masks with the wrong register address would compile but program the wrong bit layout or instance.
- Interrupt/status/ack fields expose bits but not write-one-to-clear versus read-only semantics. Driver code must rely on block-specific programming sequences.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `CM0_CM_SHAPER_RAMB_REGION_12_13` and earlier DPP0 CM shaper/blend/degamma definitions.
- The following chunk contains the rest of `DSCL2_DSCL_MEM_PWR_CTRL`, `DSCL2_DSCL_MEM_PWR_STATUS`, OBUF controls, and later DPP2 blocks.
- Register offset macros for all register names here are outside this chunk, likely in companion generated DCN offset headers.
- Field value enums and valid programming sequences for color matrices, LUT RAM selection, 3D LUT access, scaler coefficient RAM updates, memory power state changes, CRC capture, cursor update, and perfmon operation are not present.
- The code that uses these masks to perform MMIO reads/writes, synchronization, update locking, and interrupt handling is outside this generated header segment.

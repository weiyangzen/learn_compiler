# Chunk Research: chunk_8f7c6b96e009_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 27794-30320

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 4.2.0 display register header. It contains preprocessor constants only: no functions, structs, enums, inline code, or executable statements.

The requested range starts in the middle of `DSCL2_DSCL_EASF_H_BF_CNTL` and ends in the middle of `CM3_CM_GAMCOR_RAMB_REGION_4_5`. Within those boundaries it covers:

- The tail of DPP2 DSCL EASF horizontal bilateral-filter control.
- DPP2 DSCL EASF vertical bilateral-filter control, EASF PWL tables, iSharp controls, and iSharp PWL/LUT memory power control.
- DPP2 color-management post-CSC, gamma correction RAM A/B, memory power, histogram, and histogram interrupt fields.
- DPP2 DC performance monitor 12 fields.
- DPP3 top-level DPP control/CRC/host-read fields.
- DPP3 CNVC pixel-format, format, color-key, alpha, pre-dealpha, pre-CSC, pre-degam, and pre-realpha fields.
- DPP3 cursor color/matrix fields.
- DPP3 DSCL scaler, line buffer, memory power, EASF, and iSharp fields.
- DPP3 color-management post-CSC and gamma correction RAM A/B fields through the first fields of `CM3_CM_GAMCOR_RAMB_REGION_4_5`.

The chunk has 2,114 visible `#define` lines representing 393 distinct register-comment groups.

## APIs And Data Defined

The public API surface is a set of symbolic register-field constants named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed by AMD display code through token-pasting register helpers and `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated table macros. The matching offset header supplies the register address; this header supplies the bit position and bit mask for each field inside the register.

Major field families in this chunk include:

- `DSCL2_*` and `DSCL3_*` scaler fields for coefficient RAM selection/data, scaler mode, tap control, manual replication, scale ratios, filter init values, black color, recout/MPC sizes, line-buffer format and memory control, DSCL memory power status/control, output buffer control, EASF modes, ring-estimator gains/reductions, bilateral filters, PWL segments, and iSharp controls.
- `CM2_*` and `CM3_*` color-management fields for overall CM enable/mode control, post-CSC coefficient matrices, CSC biases, gamma-correction mode/control, LUT index/data/control, RAM A/B start/end/offset/channel controls, region LUT offsets, segment counts, memory power, dealpha, coefficient format, test/debug access, histogram control/data/status, and histogram interrupt control.
- `DC_PERFMON12_*` fields for performance-counter control, event-selection, counter state, perfmon control, interrupt/threshold compare fields, and counter value registers.
- `DPP_TOP3_*` fields for DPP enable/shutdown, clocking, debug bits, soft reset, CRC values/control, and host-read control.
- `CNVC_CFG3_*` fields for surface pixel format, format expansion, alpha/keying, FP conversion bias/scale, pre-dealpha, pre-CSC matrix coefficients/biases, pre-degamma, and pre-realpha.
- `CM_CUR3_*` fields for cursor mode, expansion, color values, FP scale/bias, and cursor matrix coefficients.

Repeated generated patterns are significant API contracts. Examples include:

- `*_PWL_SEGn` registers usually expose input/base/slope fields, with final segments sometimes omitting slope fields.
- Gamma region registers such as `CM2_CM_GAMCOR_RAMA_REGION_0_1` pack two regions into one register, with `LUT_OFFSET` and `NUM_SEGMENTS` fields at the repeated shifts `0x0`, `0xc`, `0x10`, and `0x1c`.
- Channel-specific gamma controls repeat for B/G/R suffixes and RAM A/RAM B banks.
- DSCL2 and DSCL3 blocks largely share the same field layout with instance-numbered prefixes.

## Control Flow

There is no direct runtime control flow in this chunk. It affects control flow indirectly by determining what bits the display driver reads, writes, or updates when higher-level code programs DPP scaler, color, cursor, histogram, and performance-monitor blocks.

The implied consuming flow is:

1. A DCN 4.2 consumer includes `dcn_4_2_0_offset.h` and this `dcn_4_2_0_sh_mask.h`.
2. Register-list macros bind a logical register name to its offset, shift, and mask constants.
3. Driver helpers build masked writes by shifting a field value by `__SHIFT` and applying the corresponding `_MASK`.
4. Hardware state changes occur through MMIO writes to the register address from the offset header.

Field order within this generated header is not runtime sequencing, but the register groups imply common programming sequences: DSCL mode/tap/ratio setup before active scaling, CM post-CSC and gamma RAM programming before enabling color transforms, histogram lock/index/data/status access around histogram reads, perfmon counter selection before enabling counters, and memory power controls before reading status bits.

## State And Data Effects

This header has no mutable software state. Its constants describe hardware bit layouts for DCN 4.2.0 display pipeline state.

Consumer writes using these fields can affect:

- DSCL2/DSCL3 scaler configuration, EASF filter behavior, iSharp sharpening, line-buffer format, output-buffer behavior, and DSCL memory power.
- CM2/CM3 color transform state, including post-CSC matrices, bias registers, gamma-correction LUTs, RAM A/B region tables, RAM channel start/end/offset parameters, HDR multiplier, dealpha, and coefficient format.
- Histogram collection state, including source selection, coefficients, biases, locking/indexing, interrupt thresholds, saturation counters, and status flags.
- DPP3 top-level DPP enable/shutdown, CRC capture, host-read access, and reset state.
- CNVC_CFG3 pixel conversion, alpha handling, keyer values, pre-CSC, pre-degamma, and pre-realpha state.
- CM_CUR3 cursor color and matrix conversion state.
- DC_PERFMON12 counter selection, compare thresholds, interrupt state, and counter values.

Consumer reads using these fields can observe memory-power status, histogram status, perfmon values/status, CRC values, line-buffer counters, and other hardware state.

## Dependencies

- Actual register addresses are outside this chunk and come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`.
- Known local includers of this header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- Register access depends on AMD display register-helper macros and generated register tables that paste these field names into read/write/update expressions.
- Semantic validation depends on the DCN 4.2.0 hardware register database that generated this file; the generator input is not visible in this chunk.
- Closely related instance blocks outside this range define adjacent DPP/DSCL/CM/CNVC/CURSOR/perfmon instances and are needed to verify instance-wide consistency.

## Risks And Invariants

- Numeric values are hardware ABI. A wrong shift or mask can write the wrong bitfield while still compiling cleanly.
- Shift/mask pairs must match exactly. For example, a field shifted to `0x1c` usually has a high-nibble or high-field mask; mismatching the mask can clobber neighboring fields.
- Token spelling is part of the API. Consumers use macro concatenation, so changing register names, field names, instance numbers, or suffix conventions can break builds or silently disconnect fields from generated tables.
- The chunk boundaries split register groups. Local completeness checks must account for missing preceding and following field defines at the boundaries.
- Repeated DSCL2/DSCL3 and CM2/CM3 layouts invite copy/paste or generation drift. Some differences may be intentional per instance, so automatic comparison should flag differences for review rather than rewriting them.
- PWL and gamma-region tables have regular packing patterns, but final segment registers may intentionally omit fields. A naive "all segments have slope" rule would report false positives.
- Several fields control memory power, resets, LUT indexing, histogram locks, or interrupt status. Incorrect masks in these areas can cause hangs, stale readings, lost interrupts, or corrupted display/color programming.
- Masks use `L`-suffixed constants. Keeping the generated integer form matters for compatibility with existing macro arithmetic and compiler expectations in this codebase.

## Unresolved Cross-Chunk References

- Lines before 27794 contain the start of `DSCL2_DSCL_EASF_H_BF_CNTL`, including `SCL_EASF_H_BF1_EN`, `SCL_EASF_H_BF2_MODE`, and `SCL_EASF_H_BF3_MODE` shift definitions.
- Lines after 30320 contain the rest of `CM3_CM_GAMCOR_RAMB_REGION_4_5`, including region 5 segment count and the masks for regions 4 and 5, followed by later RAMB region registers.
- The matching offset definitions for every register named here are outside this chunk in `dcn_4_2_0_offset.h`.
- The actual DCN 4.2.0 register tables and helper macros that bind these masks to software objects are outside this chunk.
- Hardware meaning for each field value, allowed ranges, reset values, and programming ordering constraints are not encoded here and must be resolved from hardware docs, generated register metadata, or the driver code that uses these macros.

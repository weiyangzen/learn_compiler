# Chunk Research: chunk_7054e0f901bd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 12464-15002

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the tail of the `HUBPRET3_HUBPRET_INTERRUPT` field masks, then defines the remaining HUBPRET3 read-line fields. It continues through the cursor and HUBP performance monitor fields for DCBUBP3, complete DPP0 blocks for CNVC, cursor conversion, DSCL, CM, DPP top, and DPP perfmon, and then the analogous opening DPP1 CNVC/CNVC_CUR/DSCL/CM fields. The chunk ends in the middle of `CM1_CM_GAMCOR_RAMB_REGION_20_21`: its `__SHIFT` macros are visible, but the corresponding masks are on following lines outside this requested range.

## APIs And Data Defined

- The public surface is 2,113 `#define` constants with names shaped as `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.
- The chunk has 1,051 visible shift definitions and 1,062 visible mask definitions. The imbalance is expected because the chunk begins after the `HUBPRET3_HUBPRET_INTERRUPT` shifts and ends before several `CM1_CM_GAMCOR_RAMB_REGION_20_21` masks.
- `HUBPRET3` fields define pipe vblank/read-line interrupt mask/type/clear/status bits, the current and snapshot read-line values, and read-line/vblank status booleans.
- `CURSOR0_3` fields cover cursor enable/mode/pitch/TMZ, surface address low/high, size, position, hot spot, stereo offsets, destination X offset, cursor memory power control/status, and display metadata (`DMDATA`) address, QoS, update/repeat/size, done/underflow, software control, and software data payload.
- `DC_PERFMON10` and `DC_PERFMON11` expose common DC perf-counter programming fields: event select, counted value select/type, increment mode, hardware stop/control selection, run enable, counter off/restart/interrupt control, counter state selectors, perfmon global enable/clear/start/stop, window and overflow interrupt flags, counter low/high values, and cvalue snapshot fields.
- `CNVC_CFG0` and `CNVC_CFG1` define converter input format and color processing fields: surface pixel format, alpha enable/mode, truncation, dithering, expanded color, format expansion mode, floating-point bias/scale per channel, color keyer color/alpha fields, alpha 2-bit LUT, pre-dealpha, pre-CSC mode and matrix coefficients for normal and B coefficient banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0` and `CNVC_CUR1` define cursor-composition converter fields: cursor color enable, expansion mode, clip mode, mode, monochrome color entries, and floating-point scale/bias.
- `DSCL0` and `DSCL1` define scaler and line-buffer fields: coefficient RAM tap select/data, scaler mode, tap counts, 2-tap settings, manual replication, horizontal/vertical luma and chroma ratios/init phases, black color, update and autocal controls, overscan, OTG blanking, recout and MPC sizes, LB data format, LB memory control/status, vertical counter, DSCL memory power control/status, output buffer control, and OBUF memory power control.
- `CM0` is complete in this range. It defines color-module control, post-CSC matrices, gamut-remap matrices, bias controls, gamma-correction control/LUT access, full RAM A and RAM B gamma-region descriptors for regions 0-33, HDR multiplier, memory power control/status, dealpha, coefficient format, test debug index/data, and DPP CRC values.
- `CM1` is partially visible. It includes control, post-CSC, gamut remap, bias, gamma-correction control/LUT access, complete RAM A region descriptors through 32-33, and RAM B descriptors from start controls through the visible part of region 20-21.
- `DPP_TOP0` defines top-level DPP control, soft reset, CRC control, and host read control fields.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time constants consumed by AMD display code through generated register tables and bitfield helper macros.

The typical consuming flow is:

1. A DCN 3.6.0 source file includes the matching offset and shift/mask headers.
2. Register-table macros identify a register by token-pasting the symbolic register name.
3. Field update helpers combine a value with the `__SHIFT` and `_MASK` constants to clear and set the correct bits in an MMIO register value.
4. The resulting value is written to hardware through display-core MMIO helpers.

Because these macros describe bit layout rather than algorithms, they affect control flow indirectly. A wrong shift or mask can cause later scaler setup, cursor programming, color conversion, gamma programming, memory power control, CRC, or perf-counter logic to branch on or program incorrect hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumer-visible state is hardware MMIO state: HUBPRET3 interrupt/status latches, cursor and DMDATA registers for pipe 3, DPP0/DPP1 converter/scaler/color-module registers, DPP top controls, line-buffer and memory-power controls, and DC performance counter state.
- Many fields are write-control bits (`*_EN`, `*_MODE`, `*_SEL`, `*_CLEAR`, `*_UPDATE`, power-control force/disable fields); others are read/status bits (`*_STATUS`, `*_STATE`, `*_DONE`, `*_UNDERFLOW`, perf counter active/overflow flags).
- Matrix and LUT-related fields encode signed or fixed-point coefficient payloads. Their masks are intentionally wide and often paired within one 32-bit register, for example CSC/gamut coefficient pairs and gamma RAM region offset/segment fields.
- Gamma correction uses two RAM banks (`RAMA` and `RAMB`) with repeated B/G/R channel start, slope, base, end, offset, and region-count fields. Consumer code likely depends on bank symmetry when staging or switching LUT updates.
- Instance prefixes are semantically meaningful: `CNVC_CFG0`/`DSCL0`/`CM0` belong to DPP0, while `CNVC_CFG1`/`DSCL1`/`CM1` belong to DPP1. The identical field layout is not interchangeable without changing the target hardware instance.

## Dependencies

- This header depends on the matching DCN 3.6.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, for register addresses. This chunk supplies field positions and masks only.
- Register access depends on AMD display-core MMIO helpers and generated register-list macros that paste register and field tokens into the names defined here.
- The field constants are coupled to DCN 3.6.0 hardware documentation or generator input. The source database is not present in this chunk, so numeric correctness must be validated against the generated source rather than inferred from neighboring ASICs.
- DPP programming code outside this chunk supplies the values written into CNVC, DSCL, CM, DPP top, cursor, and perfmon fields. This file does not define allowed enum values or value ranges beyond bit width.
- The repeated `DC_PERFMON10` and `DC_PERFMON11` shapes depend on external event-number definitions and perfmon users to interpret `PERFCOUNTER_EVENT_SEL`, cvalue selection, and counter state meanings.

## Risks And Invariants

- Exact macro names are an ABI for token-pasting consumers. Changing prefixes, field names, or suffix conventions breaks compilation or silently selects the wrong field.
- Shift and mask values must agree. A mask with the right field name but the wrong bit range can clear unrelated bits or fail to update the intended field.
- Instance duplication is high risk. DPP0 and DPP1 blocks have near-identical layouts; a copy/regeneration error that mixes `0` and `1` prefixes would compile but target the wrong display pipe.
- Chunk-local completeness checks need boundary awareness. The range starts with `HUBPRET3_HUBPRET_INTERRUPT` masks whose shifts are above line 12464, and ends before `CM1_CM_GAMCOR_RAMB_REGION_20_21` masks at lines 15003-15006.
- Some status/clear fields share registers with control bits. Consumers must preserve unrelated bits during read-modify-write operations, especially interrupt, underflow-clear, update, and memory-power fields.
- Gamma RAM region definitions are repetitive and easy to mis-index. Region pairs encode even and odd regions in different halves of the same register; off-by-one region names can produce visually incorrect gamma ramps without obvious compile-time failure.
- Several full-register masks use `0xFFFFFFFFL`; consumers must still respect whether the underlying field is data, address, coefficient, or counter payload.

## Unresolved Cross-Chunk References

- The `HUBPRET3_HUBPRET_INTERRUPT__*__SHIFT` definitions are before this chunk; only the masks for that register are visible here.
- The masks for `CM1_CM_GAMCOR_RAMB_REGION_20_21` and the later CM1 RAMB regions continue after line 15002.
- The rest of the DCN 3.6.0 shift/mask header contains additional DPP1 CM fields after the visible gamma RAMB section and later hardware blocks not covered by this chunk.
- The matching offset macros and base-index data are outside this chunk, so absolute MMIO addresses cannot be derived from this report alone.
- Consumer code that defines allowed enum values for modes, formats, taps, coefficient formats, perfmon events, and memory-power states is outside this generated header.

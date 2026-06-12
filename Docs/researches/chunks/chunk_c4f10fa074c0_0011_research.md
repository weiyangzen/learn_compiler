# Chunk Research: chunk_c4f10fa074c0_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 25264-27793

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for DPP instance 1 and the start of DPP instance 2. It contains C preprocessor constants only: each visible API is a `#define` for either a field bit position (`__SHIFT`) or a field bit mask (`_MASK`).

The range starts mid-register in `DC_PERFMON10_PERFCOUNTER_STATE`, after the associated `DC_PERFMON10_PERFCOUNTER_CNTL` and `CNTL2` definitions from the previous chunk. It then covers complete DPP1 top, CNVC, cursor, DSCL, color-management, and DC perfmon blocks, followed by DPP2 top, CNVC, cursor, and the beginning of DSCL2. The range ends mid-register in `DSCL2_DSCL_EASF_H_BF_CNTL`; that register's remaining shift and mask macros continue in the next chunk.

The visible range contains 2,117 `#define` lines. Major prefix counts are: `DC_PERFMON10` 90, `DPP_TOP1` 58, `CNVC_CFG1` 134, `CM_CUR1` 80, `DSCL1` 540, `CM1` 558, `DC_PERFMON11` 126, `DPP_TOP2` 58, `CNVC_CFG2` 134, `CM_CUR2` 80, and `DSCL2` 259.

## APIs And Data Defined

The API surface is macro-only and follows the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these symbols with matching register-offset macros and MMIO helper code.

Visible address-block groups include:

- `DC_PERFMON10` tail fields for perf-counter state, perfmon control, count-off interrupt behavior, current value/status/ack, low/high counter value, and perfmon read selection.
- `DPP_TOP1` and `DPP_TOP2` top-level controls for DPP clock enable/gating disable, soft resets for CNVC/DSCL/CM/OBUF/HIST subblocks, DPP CRC result/control registers, and host-read rate control.
- `CNVC_CFG1` and `CNVC_CFG2` conversion/configuration controls for surface pixel format, alpha plane enable, format expansion/conversion, CNVC bypass and alignment, clamp behavior, update-pending status, channel crossbar selection, FP bias/scale, color keyer channels, 2-bit alpha LUTs, pre-dealpha, pre-CSC mode and matrix coefficients for A/B sets, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR1` and `CM_CUR2` cursor color-management fields for cursor mode/enable/2x magnification/pitch/line-buffer settings, cursor color entries, floating-point scale/bias, matrix mode, and cursor matrix coefficients for A/B sets.
- `DSCL1` full scaler block definitions for coefficient RAM tap selection/data, scaler mode, tap control, 2-tap controls, manual replication, horizontal/vertical luma/chroma scale ratios and filter init values, black color, DSCL update/autocal, extended overscan, OTG blanking, recout/MPC sizes, line-buffer format and memory partitioning, memory power controls/status, OBUF controls, EASF horizontal/vertical controls, sharpness/color-space matrices, ring-estimation controls, BF PWL segments, image-sharpening mode, nonlinear delta controls, noise detection/gain PWL, LBA PWL segments, and sharpening LUT memory power.
- `CM1` color-management definitions for CM enable/control, post-CSC controls and A/B matrix coefficients, bias registers, gamma-correction control/LUT access, RAM A and RAM B start/end/slope/base/offset/region programming, HDR multiplier coefficient, memory power control/status, dealpha, coefficient format, test-debug index/data, histogram control, histogram scale/coefficient/bias inputs, lock/index/data/status, and histogram interrupt control.
- `DC_PERFMON11` complete DPP1 perfmon block for counter control, counted value type, hardware stop/count-off selections, per-counter state, perfmon control, interrupt status/ack, counter value, high/low access, and read selection.
- `DSCL2` begins the DPP2 scaler block and covers the same early DSCL register families as `DSCL1` through the first fields of `DSCL2_DSCL_EASF_H_BF_CNTL`.

Common mask patterns are 32-bit register masks such as `0xFFFFFFFFL`, low/high 16-bit paired fields such as `0x0000FFFFL` and `0xFFFF0000L`, 14-bit geometry fields packed at bits 0 and 16, and bit/nibble-aligned control fields. The numeric values encode layout only; they do not encode reset values, access permissions, or legal semantic ranges.

## Control Flow

There is no executable control flow in this chunk. The header contributes compile-time constants used by downstream AMDGPU/DC code.

The implied consumer flow is:

1. DCN 4.2.0 code includes this shift/mask header with the matching offset/base-address header.
2. Generated register tables or helper macros paste register and field tokens into the names defined here.
3. Register access helpers read a 32-bit MMIO value, isolate fields with `_MASK`, shift values by `__SHIFT`, and write updated values back when programming hardware.
4. Hardware-visible behavior occurs in those consumers, not in this file.

Some register families imply ordering-sensitive consumer behavior that the header does not enforce: selector/data access for coefficient RAM, gamma LUTs, histogram RAM, and test-debug registers; update-pending or update-trigger sequencing for CNVC/DSCL/CM state; and status/ack handling for perfmon and histogram interrupts.

## State And Data Effects

This chunk declares immutable preprocessor constants and has no storage, functions, mutable state, or side effects.

The hardware state domains described by these macros include:

- DPP clocking and reset state for DPP instances 1 and 2.
- CRC capture configuration and CRC result readback.
- Surface format conversion, alpha processing, color keying, pre-degamma, and pre-CSC setup for CNVC instances 1 and 2.
- Cursor format, positioning-related buffer controls, cursor colors, and cursor color-space conversion matrices for cursor color-management instances 1 and 2.
- DPP1 DSCL scaler state: tap/coefficient selection, scaling ratios, viewport/output sizing, line-buffer memory partitioning, memory power, overscan/blanking geometry, EASF/ring-estimation/bright-feature tuning, image-sharpening controls, PWL tables, and sharpening LUT power state.
- DPP1 CM state: post-CSC matrices, gamma-correction LUT/RAM programming, histogram capture/status/interrupt state, HDR multiplier, memory power, and debug access.
- DPP1 perfmon state for counters 10 and 11, including count configuration, run/stop behavior, count-off interrupt status/ack, selected counter readback, and current counter value.
- DPP2 early DSCL state through EASF horizontal BF control; later DSCL2 tuning registers are outside this chunk.

Because this is generated register metadata, the same field names under instance-specific prefixes are distinct APIs. For example, `DSCL1_SCL_MODE__SCL_MODE_MASK` and `DSCL2_SCL_MODE__SCL_MODE_MASK` may have the same bit layout but refer to different hardware instances when paired with their offset macros.

## Dependencies

- This chunk depends only on the C preprocessor syntactically; no types, functions, or declarations are introduced.
- It is semantically paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` and related generated DCN 4.2.0 offset/base headers that supply addresses for these symbolic registers.
- Runtime use depends on AMDGPU display-core register access helpers and generated register tables that combine offsets, masks, and shifts.
- Field meanings depend on the DCN 4.2.0 hardware register specification. This header records bit positions and masks, not behavioral rules.
- The repeated DPP1/DPP2 and perfmon instance blocks depend on caller-side instance selection. The preprocessor cannot validate whether a consumer used the intended physical block.

## Risks And Invariants

- Shift/mask consistency is the core invariant. A mask occupying bits 16-31 must match shift `0x10`; a bad generated value will compile cleanly but corrupt unrelated register bits.
- Range boundaries intentionally break complete-register pairing. `DC_PERFMON10_PERFCOUNTER_STATE` begins with shifts in this chunk after preceding `DC_PERFMON10` definitions, and `DSCL2_DSCL_EASF_H_BF_CNTL` ends before all of its fields and masks are visible.
- Repeated DPP instance macros are deliberately similar. Treating the `1` and `2` instance prefixes as interchangeable would program or read the wrong hardware instance once offsets are applied.
- Selector/data register families need external sequencing. `SCL_COEF_RAM_TAP_SELECT` must be interpreted with `SCL_COEF_RAM_TAP_DATA`, gamma LUT index/control must bracket LUT data access, histogram index/data/status fields require histogram control context, and test-debug index/data fields require matching debug selection.
- Several fields expose status, pending, interrupt-status, or ack semantics, such as `CNVC_UPDATE_PENDING`, `PERFCOUNTER_INT*_STATUS`, `PERFCOUNTER_INT*_ACK`, `PERFMON_CNTOFF_INT_STATUS`, `PERFMON_CNTOFF_INT_ACK`, `CM_HIST_STATUS`, and `CM_HIST_INT_CONTROL`. The macros cannot tell readers which fields are read-only, write-one-to-clear, sticky, or timing-sensitive.
- Full-register masks with `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on consumers using unsigned-width-safe arithmetic and preserving unaffected bits during read-modify-write operations.
- Generated headers should normally be regenerated from the ASIC register source rather than hand-edited; manual edits risk silently diverging from the matching offset header and hardware specification.

## Unresolved Cross-Chunk References

- Lines before 25264 contain the beginning of the `DC_PERFMON10` block, including `DC_PERFMON10_PERFCOUNTER_CNTL`, `DC_PERFMON10_PERFCOUNTER_CNTL2`, and the context leading into `DC_PERFMON10_PERFCOUNTER_STATE`.
- Lines after 27793 continue `DSCL2_DSCL_EASF_H_BF_CNTL`, then the remaining DSCL2 EASF BF, PWL, image-sharpening, and later DPP2/CM/perfmon fields.
- The matching offset/base definitions for every symbolic register are outside this chunk in the DCN 4.2.0 generated offset headers.
- Runtime users that decide when to program DPP top, CNVC, cursor, DSCL, CM, perfmon, histogram, or debug fields are outside this header.
- Access permissions, reset values, write-one-to-clear behavior, legal value encodings, and required programming order are not represented in this chunk and must be resolved from consumer code or the hardware register specification.

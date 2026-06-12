# Chunk Research: chunk_db386ac964fd_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 34855-37231

## Scope

This chunk is a generated-style AMD DCN 3.0 register field mask header slice. It defines C preprocessor constants for memory-mapped display hardware registers: `*_SHIFT` values for field bit positions and `*_MASK` values for isolating/updating those fields. There are no functions, types, variables, includes, or executable C statements in the requested range.

The range begins inside the tail of the `OTG5` timing generator field definitions, with `OTG5_OTG_REQUEST_CONTROL__OTG_REQUEST_MODE_FOR_H_DUPLICATE__SHIFT`, and ends inside the `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` mask list. Both boundaries are therefore cross-chunk continuations rather than complete logical module boundaries.

## APIs And Data Defined

The public API surface is the set of generated macro names used by AMDGPU Display Core register helpers. Each visible field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT`: the field's least-significant bit index.
- `<REGISTER>__<FIELD>_MASK`: the raw register mask for the field.

Major register groups visible in this chunk:

- `OTG5_*`: tail of output timing generator 5 fields for horizontal duplicate request mode, DSC start position, pipe update pending/status bits, and a spare register.
- `dce_dc_optc_optc_misc_dispdec`: OPTC miscellaneous selection, clock, ODM memory power, and status fields. This includes `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL2`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON19_*` performance counter and monitor fields, including event selection, count mode, counter state, report count, counter-off interrupt control, cvalue interrupt/ack bits, and high/low value read fields.
- `dce_dc_dio_dout_i2c_dispdec`: DIO I2C/DDC control fields. This covers controller start/reset/select/transaction count, software/DMCU arbitration, interrupt control, software and hardware status for DDC1-DDC6, DDC speed/setup timing, transaction descriptors 0-3, indexed data access, EDID detect control, read-request interrupts, scratch registers, DIO memory power control/status, DIO clocks, power management, soft reset, HDMI RX status timing, and generic interrupt message/clear fields.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd5_dispdec`: six repeated hot-plug detect blocks. Each HPD instance defines interrupt status/control, HPD enable and timers, fast-train control, and connect/disconnect toggle filter delays.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON20_*` performance monitor fields with the same shape as `DC_PERFMON19_*`, but attached to the DIO block.
- `dce_dc_dio_dp_aux0_dispdec`, `dce_dc_dio_dp_aux1_dispdec`, and part of `dce_dc_dio_dp_aux2_dispdec`: DisplayPort AUX channel fields for AUX enable/reset, software transaction control, arbitration, interrupts, software/LS status and data windows, DPHY TX/RX timing/status, GTC sync control/error/status, and AUX PHY wake control where fully visible.

## Control Flow

There is no local control flow in this header chunk. The constants affect runtime behavior only through external driver code that includes this header and performs register accesses.

Expected consuming flow outside this chunk is:

1. Select a register address from the companion DCN 3.0 address header.
2. Use the field's `SHIFT` and `MASK` constants with AMDGPU/DC register access helpers to pack values, extract values, or perform read-modify-write updates.
3. For status and interrupt registers, read status bits, write ACK/CLEAR fields where required, and configure enable/type/mask bits.
4. For I2C/DDC and AUX blocks, sequence hardware transactions by programming control/data fields, waiting on done/status bits, and handling timeout, NACK, defer, overflow, HPD disconnect, or link-service update indications.

The chunk itself does not encode transaction policy, legal enum values, polling loops, reset sequencing, or interrupt service behavior.

## State And Data Effects

This chunk has no storage and mutates no state. It describes stateful hardware fields:

- `OTG5_*` fields expose timing-generator request, DSC start, and pipe update state.
- OPTC miscellaneous fields select DWB/GSL sources, gate or observe OPTC clocks, and force/disable/report ODM memory power states for memory slices 0-11.
- `DC_PERFMON19_*` and `DC_PERFMON20_*` fields expose performance event selection, count modes, run enable start/stop selection, counter active/state bits, interrupt enable/status/ack fields, and counter value reads.
- DIO I2C fields represent the shared DDC controller's command state, arbitration ownership, per-DDC hardware status, EDID detection, data FIFO/index windows, timing/prescale settings, and read-request interrupt state.
- HPD fields represent connector hot-plug sense, delayed sense, RX interrupt status, polarity/enables/acks, debounce/filter timers, HPD enable, and fast-training trigger timing.
- DP AUX fields represent AUX controller enable/reset, HPD binding, software and link-service transaction state, data buffers, arbitration against DMCU/software users, PHY timing, TX/RX status, GTC sync configuration, and GTC sync error/status/ack state.

If any mask or shift is wrong, the failure would surface in hardware programming paths, not in this header directly. Likely symptoms include broken display detection, failed EDID reads, incorrect HPD interrupts, bad AUX transactions, incorrect power gating, or misleading performance counter readings.

## Dependencies

- This file depends only on the C preprocessor for the definitions in this range.
- The masks are meant to be paired with register address constants from the same generated DCN 3.0 ASIC register include tree, such as the companion `dcn_3_0_0_d.h` style address header.
- Consumers are AMDGPU/DC display code using register helper macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction helpers, or equivalent MMIO read/write helpers.
- Semantic correctness depends on AMD DCN 3.0 hardware register metadata. This chunk gives bit layout only; it does not document reset values, valid enum values, access permissions, side effects, or write-one-to-clear rules.
- Several blocks are repeated hardware instances. Consumer code is expected to select the correct numeric instance (`HPD0`-`HPD5`, `DP_AUX0`-`DP_AUX2`, DDC1-DDC6, perfmon 19/20) consistently with the matching address definitions.

## Risks And Invariants

- The chunk is not self-contained. It starts after the comment and possible earlier fields for `OTG5_OTG_REQUEST_CONTROL`, and it ends before the remaining `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` masks and subsequent AUX2 fields.
- Every `SHIFT`/`MASK` pair must agree. A mask with the wrong bit width or offset can silently corrupt neighboring fields during read-modify-write operations.
- Repeated instance blocks should remain structurally identical except for the instance prefix. Divergence between HPD instances, DDC channels, or AUX channels is likely a generation error unless explicitly documented by hardware metadata.
- Interrupt/status registers use mixed naming such as `*_INT`, `*_ACK`, `*_MASK`, `*_CLEAR`, `*_EN`, and `*_TYPE`. The header does not say which fields are read-only, write-one-to-clear, latched, or level-sensitive, so consumers must rely on external hardware semantics.
- I2C/AUX arbitration fields expose overlapping request/pending aliases, for example software and DMCU use/pending bits sharing masks in AUX arbitration. Driver code must treat these aliases according to the register spec.
- High-bit masks use the `L` suffix, including values such as `0x80000000L`, `0xE0000000L`, and `0xF0000000L`. Any regeneration or porting must preserve integer widths suitable for 32-bit register masks.
- Manual edits are high risk because this file appears generated from ASIC metadata and is consumed by low-level display hardware paths.

## Unresolved Cross-Chunk References

- The full `OTG5_OTG_REQUEST_CONTROL` register context starts before line 34855.
- The complete `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` mask list continues after line 37231, including at least the acknowledge and controller-state masks visible immediately after the range.
- Later `DP_AUX2` GTC sync status and PHY wake definitions are outside this chunk, while analogous complete definitions for `DP_AUX0` and `DP_AUX1` are visible here.
- Register address constants are outside this mask header slice, so this chunk alone cannot map any field to an MMIO offset.
- Driver usage sites are outside the chunk; they are needed to determine which fields are actively used for DCN 3.0 display bring-up, HPD handling, EDID/DDC reads, AUX link training, power management, and perf monitoring.
- Hardware metadata is outside the chunk; valid field values, reset defaults, access modes, and side effects remain unresolved.

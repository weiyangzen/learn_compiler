# Chunk Research: chunk_98286c6035ab_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 29929-32326

## Scope

This chunk is a generated-style AMD DCN 3.0.2 register field header slice. It contains only C preprocessor constants: each hardware register field is represented by a `__SHIFT` macro and a matching `__MASK` macro. There are no functions, structs, enums, executable statements, or local includes in this line range.

The slice starts at `OTG4_OTG_STEREO_STATUS`, after prior OTG4 status/counting definitions, and ends inside the `DP_AUX1_AUX_DPHY_TX_CONTROL` field group. It covers 2170 `#define` lines across several display-controller address blocks.

## APIs and Data Surface

The API surface is macro-only. Consumers combine the register address definitions from sibling `*_offset.h`/`*_d.h` files with these field masks and shifts to construct register reads, writes, and read-modify-write operations.

Main macro families in this chunk:

- `OTG4_*`: output timing generator 4 field definitions for stereo, snapshots, interrupts, update locks, double buffering, blank colors, vertical interrupts, CRC capture, static screen state, 3D structure, global sync lock, DRR timing, DTO, DSC start position, and pipe update status.
- OPTC misc: `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON17_*`: performance counter/control/value fields for the OPTC perfmon block.
- `DC_I2C_*`: DIO I2C software control, arbitration, interrupts, SW status, DDC1-DDC5 hardware status/speed/setup, transaction registers, data, EDID detect, read-request interrupt, scratch registers, DIO memory power, clock gating, resets, HDMI RX status timer, and generic interrupt fields.
- `HPD0_*` through `HPD4_*`: hot-plug-detect interrupt/status/control/timer/filter fields, repeated with per-instance prefixes.
- `DC_PERFMON18_*`: performance counter/control/value fields for the DIO perfmon block.
- `DP_AUX0_*`: complete AUX0 control, software and link-service control/status/data, DPHY TX/RX control/status, GTC sync control/error/status, and AUX PHY wake fields.
- `DP_AUX1_*`: beginning of AUX1, through `DP_AUX1_AUX_DPHY_TX_CONTROL`.

## Control Flow

There is no runtime control flow in this chunk. The logical control flow implied by the fields is hardware sequencing:

- OTG4 update programming uses lock and pending bits such as `OTG_UPDATE_LOCK`, `OTG_MASTER_UPDATE_LOCK`, `UPDATE_LOCK_STATUS`, `OTG_UPDATE_PENDING`, and per-feature double-buffer pending bits. Driver code must typically set/clear locks around timing-related programming and then poll pending/status bits.
- OTG4 interrupt flows pair enable/mask/type/status/clear fields. Examples include vertical interrupt controls, snapshot interrupts, GSL/vsync-gap interrupts, global sync status events, and DRR timing event status.
- OTG4 CRC control fields select continuous versus one-shot capture modes, source selection, stereo/interlace modes, and expose CRC data registers plus channel masks.
- DC I2C and DP AUX flows expose a common hardware transaction pattern: request/control fields start operations; arbitration fields coordinate SW/DMCU access; interrupt fields expose done/ack/mask bits; status fields report completion, timeout, overflow, disconnect, partial-byte, invalid signaling, NACK-like errors, and reply byte counts; data/index fields read or write transaction payload bytes.
- HPD flows expose sense/status bits, polarity/enable/ack control, connection and RX interrupt timing, fast-training delays, and toggle filter delays for each HPD instance.
- Perfmon blocks expose event selection, run/stop selection, counted-value selection, interrupt enable/status/ack, state selection, and low/high result fields.

## State and Register Semantics

Important state exposed by this chunk includes:

- OTG4 stereo and 3D state: current eye, stereo sync output/selection, force-next-eye pending state, current 3D structure state, stereo enable, field-number selection, and 3D frame-count reset/pending fields.
- OTG4 timing/update state: snapshot position/frame counters, vertical interrupt line windows, VSTARTUP/VUPDATE/VREADY parameters, global sync event status/clear bits, update locks, keepout windows, global update lock selection, manual flow/trigger controls, DRR event windows/ranges, and pipe update pending bits.
- OTG4 display data state: blank color channel fields split across base 10-bit components and extension fields, DSC start position, request mode for horizontal duplicate, and static-screen interrupt/override status.
- OPTC/ODM state: DWB and GSL source selection, OPTC clock gating/test clock, ODM memory power force/disable/status for memory banks 0-9, and spare registers.
- DIO state: I2C bus ownership, DDC line setup/speed/status, EDID detect states, transaction slots, scratch registers, DIO/DIG clock gating, DIG FE/BE soft reset, DIO memory power state/control, HDMI RX status timer, and generic interrupt message/clear fields.
- HPD state: raw and delayed HPD sense, HPD RX interrupt state, connect/disconnect debounce timer values, interrupt polarity/enable/ack, connection timers, RX interrupt timers, and fast-train delay enables.
- AUX state: AUX enable/reset/reset-done, HPD selection, impedance calibration request, test/deglitch/spare fields, SW and link-service transaction status, AUX arbitration, interrupt ack/mask/status, payload byte data/indexing, DPHY timing controls, TX/RX state, GTC sync controller state, GTC error thresholds, and PHY wake request/ack state.

## Dependencies

This header slice depends on the surrounding generated register ecosystem:

- Register address macros are not in this chunk. The `mm*`/`reg*` address and base-index definitions live in matching offset/address headers such as `dcn_3_0_2_offset.h` or related generated ASIC register headers.
- Driver-side access helpers are outside this chunk. Typical consumers use macros like `REG_SET`, `REG_UPDATE`, field-list structures, or generated register tables to pair these masks/shifts with MMIO register addresses.
- Semantic meanings of enumerated field values are not defined here. Multi-bit fields such as `AUX_ARB_STATUS`, `OTG_GSL_MASTER_MODE`, `PERFCOUNTER_INC_MODE`, `DC_I2C_DDC_SELECT`, `ODM_MEM*_PWR_FORCE`, and CRC source selectors require external hardware docs or driver constants.
- The repeated HPD, DDC, AUX, DIG, ODM, and perfmon patterns depend on instance mapping elsewhere. This chunk gives per-instance bit layouts but not which physical connector or engine each instance maps to at runtime.

## Risks and Edge Cases

- The file is generated and macro-dense. Manual edits risk desynchronizing field masks from silicon definitions.
- Several macro names include a duplicated `MASK` suffix because the hardware field itself is named `*_MASK`, for example interrupt mask fields such as `AUX_SW_DONE_MASK_MASK` and CRC channel mask fields. Consumers must distinguish the field name from the generated bit-mask suffix.
- Some fields have alias macros sharing the same shift and mask, such as AUX arbitration request/pending aliases (`AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; similarly for DMCU). Code that treats macro names as unique hardware fields should account for aliases.
- Many status/ack/clear fields are write-sensitive hardware controls. Using masks without preserving neighboring bits can acknowledge interrupts, clear events, or trigger resets unintentionally.
- The chunk crosses multiple address blocks. Any automated parser must retain address-block context from comments, but comments are not formal C symbols.
- DP AUX0 and AUX1 are highly parallel, but this slice only includes the beginning of AUX1. Cross-instance comparisons should not assume AUX1 is incomplete in the file, only in this chunk.
- Some field widths differ from older ASIC generations. For example, `DP_AUX*_AUX_SW_STATUS__AUX_ARB_STATUS_MASK` is `0xE0000000L` in this DCN 3.0.2 slice, while older DCE headers may use narrower masks. Cross-generation sharing must use the ASIC-specific header.

## Unresolved Cross-Chunk References

- The line range starts after earlier OTG4 status/counting definitions. Preceding chunk(s) likely define `OTG4_OTG_STATUS`, count/reset, forced-vsync, and related timing fields that complete the OTG4 programming model.
- The line range ends inside `DP_AUX1_AUX_DPHY_TX_CONTROL`; following chunk(s) should contain AUX1 RX control/status, GTC sync, PHY wake, and subsequent AUX instances or DIO blocks.
- Register address/base-index definitions for every macro family are outside this chunk and must be consulted to map fields to MMIO offsets.
- Higher-level driver code using these masks is outside this header. Behavior such as lock ordering, polling timeouts, interrupt acknowledgment policy, and connector-to-HPD/AUX/DDC mapping cannot be proven from this chunk alone.

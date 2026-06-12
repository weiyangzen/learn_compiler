# Chunk Research: chunk_1764bf9b62a6_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 37389-39778

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 register shift/mask header. It contains C preprocessor constants for AMD display hardware bitfields, not executable code. The range starts inside `DP3_DP_DPHY_8B10B_CNTL`, after the `__SHIFT` definitions for that register and at the corresponding `*_MASK` definitions, then covers the remainder of the visible `DP3` DisplayPort block, all of a `DIG3` HDMI/TMDS block, all of a `DP4` DisplayPort block, and the beginning of a `DIG4` HDMI block. It ends inside `DIG4_HDMI_GC`, after the `HDMI_PACKING_PHASE__SHIFT` macro and before the rest of that register's shift/mask definitions.

The chunk has 2,390 physical lines and 2,175 visible `#define` lines. It is generated register metadata: every API exposed here is a macro whose name encodes a hardware register and field, and whose value is either a bit shift or a mask literal.

## APIs And Data Defined

- The public API surface consists of `#define` macros named in the pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros provide bit positions, usually as small hexadecimal integer literals such as `0x0`, `0x4`, `0x8`, `0x10`, or `0x18`.
- `_MASK` macros provide the bit mask for the same field, usually with an `L` suffix, such as `0x00000001L`, `0x0000FFFFL`, or `0xFFFF0000L`.
- The first three lines define only masks for `DP3_DP_DPHY_8B10B_CNTL` fields: reset, external disparity, and current disparity. Their shift macros are in the previous chunk.
- The `DP3` section defines DisplayPort physical layer, secondary-data packet, multi-stream, MSA timing, MSO, DSC, double-buffering, ALPM, and GSP packet fields from `DP3_DP_DPHY_PRBS_CNTL` through `DP3_DP_GSP_EN_DB_STATUS`.
- The `DIG3` address block begins at `// addressBlock: dce_dc_dio_dig3_dispdec` and defines front-end digital control, output CRC, generated patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, ACR N/CTS values and status, AFMT, back-end enable/control, TMDS controls, digital version, and forced-disable fields.
- The `DP4` address block begins at `// addressBlock: dce_dc_dio_dp4_dispdec` and defines the same broad DisplayPort field families for DP link instance 4: link control, pixel format, MSA colorimetry/misc/timing/VBID, video stream and timing controls, DPHY setup/training/CRC/scrambler/fast-training, secondary data, MST/MSE slot allocation and status, MSO, DSC, DB, metadata, ALPM, and GSP8-GSP11 controls.
- The `DIG4` address block begins at `// addressBlock: dce_dc_dio_dig4_dispdec` and defines the first part of the digital/HDMI field set for DIG instance 4, through the first four shift macros in `DIG4_HDMI_GC`.

Major register groups visible in the chunk include:

- DP DPHY test/training fields: PRBS enable/select/seed, scrambler disable/advance/BS count/K-code, CRC enable/control/result, MST CRC phase status and acknowledgement, fast-training state and completion acknowledgement.
- DP secondary-data packet fields: ASP/ATP/AIP/ACM/GSP/MPG/ISRC enables, packet framing, audio N/M values and readbacks, timestamp mode, ASP coding type/priority/version, GSP send/pending/deadline/line-number fields, GSP enable double-buffer status, and metadata packet controls.
- DP MST/MSO/DSC fields: MSE rate X/Y, slot allocation tables and update bits, link timing, blank-code/timestamp/zero-encoder controls, SAT status readbacks, MSA timing values, MSO secondary-stream enables, DSC mode, slice width, and bytes-per-pixel.
- DP update and low-power fields: `DP*_DB_CNTL` pending/taken/lock/disable fields, VBID override fields, and `DP*_ALPM_CNTL` sleep/standby send/pending/immediate/line-number fields.
- HDMI and DIG fields: source selection, stereo sync, start, digital bypass, pixel selection, Dolby Vision status, output CRC, clock/test/random patterns, FIFO calibration/error fields, HDMI scramble/deep-color/error handling, audio/ACR/VBI/infoframe/generic packet send controls, immediate-send pending status, GC AVMUTE and packing-phase fields, ACR values/status, AFMT, DIG back-end state, TMDS control characters, DC balancer fields, and digital version/disable bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor macros are compile-time data used by AMD display driver code that programs MMIO registers.

Typical consuming flow is indirect:

1. DCN 3.1.2 display code includes this shift/mask header together with the matching offset header.
2. Register-list or field-list macros paste register and field names into the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` names defined here.
3. Register access helpers read a 32-bit MMIO value, clear the mask, shift a field value into position, and write the updated register, or read and unshift masked fields for status.
4. Higher-level DisplayPort and HDMI control paths use these helpers while enabling links, training PHYs, configuring secondary packets, programming MST/MSO/DSC state, sending infoframes or generic packets, handling CRC/status interrupts, and managing double-buffered updates.

Because this chunk is pure macro data, its only control-flow effect is through consumers. Incorrect masks or shifts can make otherwise-correct driver logic branch on the wrong status bit, fail to acknowledge hardware state, or write an intended field into neighboring bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe mutable hardware state in DP3, DP4, DIG3, and the visible beginning of DIG4.
- Status-style fields expose hardware state to consumers, including CRC result validity, MST CRC phase lock/error, fast-training completion, GSP send pending/active/deadline missed, double-buffer pending/taken, metadata packet missed, HDMI error status, FIFO errors/calibration, ACR status, DIG back-end state, TMDS CRC status, and force-disable status.
- Control-style fields are used by consumers to mutate hardware state, including DP scrambler/PRBS/CRC configuration, fast training, secondary-data packet scheduling, MSE slot allocation, MSA timing, MSO secondary packet enables, DSC controls, ALPM sleep/standby signaling, HDMI scrambling/deep color, infoframe/generic-packet sending, AVMUTE, TMDS control generation, and digital front/back-end enablement.
- Many register blocks repeat by instance. `DP3_*` and `DP4_*` share a nearly identical field layout with different instance prefixes; `DIG3_*` and `DIG4_*` also share HDMI/DIG field layouts. Consumers depend on the prefix selecting the intended hardware instance.

## Dependencies

- This header depends on the matching generated offset header for DCN 3.1.2, which supplies the register addresses that pair with these field masks and shifts.
- The macro naming convention is a dependency: generated register tables and helper macros rely on exact token-pasting names such as `DP4_DP_SEC_CNTL__DP_SEC_STREAM_ENABLE_MASK`.
- Consumer code is expected under AMDGPU display/DCN modules, especially DisplayPort link programming, DIO/DIG, HDMI, AFMT/audio/infoframe, MST/MSO/DSC, and register-access helper paths.
- Hardware meaning comes from the DCN 3.1.2 ASIC register database. This chunk provides field positions and masks only; it does not define enumerated values, legal value ranges beyond mask width, sequencing rules, or reset defaults.
- Adjacent generated blocks in this same file provide the missing beginning and ending context for partial registers at the chunk boundaries.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a mask or shift can silently target the wrong hardware field.
- Shift/mask pairs must remain consistent. For a field at shift `n`, the corresponding mask must cover the intended width at bit `n`; consumers often assume both macros are correct and do not validate them.
- The requested range starts mid-register. The three visible `DP3_DP_DPHY_8B10B_CNTL` masks depend on `DP3_DP_DPHY_8B10B_CNTL__DPHY_8B10B_RESET__SHIFT`, `...EXT_DISP__SHIFT`, and `...CUR_DISP__SHIFT` from the previous chunk.
- The requested range ends mid-register. `DIG4_HDMI_GC__HDMI_PACKING_PHASE_OVERRIDE__SHIFT` and all `DIG4_HDMI_GC` masks are in the next chunk, so local pair-completeness checks will report this chunk as incomplete.
- Repeated DP3/DP4 and DIG3/DIG4 layouts are intentionally similar. Copy/paste or generator alignment errors could compile cleanly while binding a field name to the wrong instance prefix.
- Some fields are write-one-to-acknowledge, pending/status, or double-buffer control bits by naming convention, but the access semantics are not encoded in this header. Consumers must know which fields are safe to write, poll, or clear.
- Full-width and high-bit masks such as `0x80000000L` require care in code that treats values as signed integers. The macros use `L`, and consumers should preserve expected unsigned register behavior.
- Generated headers are brittle API surfaces: renaming fields, normalizing comments, or manually reformatting names can break token-pasting users even when C syntax remains valid.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `DP3_DP_DPHY_8B10B_CNTL`, including its register comment and three shift macros at lines 37385-37388.
- Previous chunks: earlier DP3 registers before `DP3_DP_DPHY_8B10B_CNTL`, including DP3 link, pixel-format, MSA, video stream, steering FIFO, link framing, DPHY control, symbol, and training-pattern definitions.
- Next chunk: the remainder of `DIG4_HDMI_GC`, all following DIG4 HDMI generic packet line controls, ACR values/status, AFMT, DIG back-end, TMDS, version, and force-disable definitions.
- External matching files: the DCN 3.1.2 offset header and any register-list headers that bind these field macros to concrete MMIO addresses.
- External driver code: link training, MST/MSO/DSC setup, HDMI packet programming, audio/AFMT handling, CRC/status interrupt code, and double-buffer update paths that determine the operational sequencing for these fields.
- External hardware specification or generator database: required to confirm reset values, read/write permissions, write-one-to-clear behavior, timing constraints, and legal encoded values for multi-bit fields.

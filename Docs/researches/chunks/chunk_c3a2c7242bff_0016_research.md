# Chunk Research: chunk_c3a2c7242bff_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 37210-39655

## Scope Notes

This chunk is a generated DCN 1.0 register shift/mask header slice for the display I/O blocks around DIG5/DP5 and DIG6/DP6. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or initialization code.

The requested range begins inside the `DIG5_AFMT_ISRC1_1` field group, continues through the rest of the DIG5 HDMI/audio formatter and TMDS mask definitions, covers the `dce_dc_dio_dp5_dispdec` address block, covers most of the `dce_dc_dio_dig6_dispdec` address block, starts the `dce_dc_dio_dp6_dispdec` address block, and ends inside the `DP6_DP_SEC_CNTL2` mask group. Within the range there are 2162 `#define` lines: 1082 shift macros and 1080 mask macros, with the mismatch caused by the partial first and last register groups.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 1.0 bitfield positions and masks. Consumers pair these names with register addresses from `dcn_1_0_offset.h` and with AMDGPU/DC register read/write helpers.

Major visible macro groups:

- DIG5 audio formatter and HDMI packet fields:
  - `DIG5_AFMT_ISRC1_1` tail masks, then complete `DIG5_AFMT_ISRC1_2` through `DIG5_AFMT_ISRC2_3` UPC/EAN/ISRC byte packing fields.
  - `DIG5_HDMI_GENERIC_PACKET_CONTROL1/2/3` send, continuous-send, and line-number controls for generic HDMI packets.
  - `DIG5_HDMI_DB_CONTROL` double-buffer state/control bits: pending, taken, clear, lock, and disable.
  - `DIG5_AFMT_MPEG_INFO*`, `DIG5_AFMT_GENERIC_HDR`, and `DIG5_AFMT_GENERIC_0` through `DIG5_AFMT_GENERIC_7` byte fields for HDMI/audio formatter infoframe payload storage.
  - `DIG5_HDMI_ACR_*` and `DIG5_HDMI_ACR_STATUS_*` fields for HDMI audio clock regeneration N/CTS values and sent status.
  - `DIG5_AFMT_AUDIO_INFO*`, `DIG5_AFMT_60958_*`, CRC, ramp, status, audio packet, VBI packet, infoframe, and audio source controls.
  - `DIG5_DIG_BE_*`, `DIG5_TMDS_*`, `DIG5_DIG_VERSION`, `DIG5_DIG_LANE_ENABLE`, `DIG5_AFMT_CNTL`, and `DIG5_AFMT_VBI_PACKET_CONTROL1`.
- DP5 DisplayPort block under visible address-block comment `dce_dc_dio_dp5_dispdec`:
  - Link and stream setup: `DP5_DP_LINK_CNTL`, `DP5_DP_PIXEL_FORMAT`, `DP5_DP_MSA_COLORIMETRY`, `DP5_DP_CONFIG`, `DP5_DP_VID_STREAM_CNTL`, `DP5_DP_STEER_FIFO`, `DP5_DP_MSA_MISC`, `DP5_DP_VID_TIMING`, `DP5_DP_VID_N`, `DP5_DP_VID_M`, `DP5_DP_LINK_FRAMING_CNTL`, `DP5_DP_HBR2_EYE_PATTERN`, `DP5_DP_VID_MSA_VBID`, and interrupt controls.
  - Physical/link training and CRC: `DP5_DP_DPHY_CNTL`, training-pattern select, symbol registers, 8b/10b control, PRBS, scramble, CRC enable/control/result/MST status, fast training, bit-swap/load controls, and HBR2 pattern control.
  - Secondary data packets and audio: `DP5_DP_SEC_CNTL`, `DP5_DP_SEC_CNTL1`, `DP5_DP_SEC_FRAMING1` through `4`, audio N/M and readback registers, timestamp, packet control, and generic secondary packet controls `DP5_DP_SEC_CNTL2` through `7`.
  - MST/MSO/DSC: `DP5_DP_MSE_RATE_*`, `DP5_DP_MSE_SAT*`, SAT update/status, link timing, misc control, `DP5_DP_MSO_CNTL`, `DP5_DP_MSO_CNTL1`, and `DP5_DP_DSC_CNTL`.
  - `DP5_DP_DB_CNTL` and `DP5_DP_MSA_VBID_MISC` close the visible DP5 block.
- DIG6 digital frontend, HDMI/audio formatter, and TMDS groups:
  - `DIG6_DIG_FE_CNTL`, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet controls, and AFMT interrupt status.
  - DIG6 repeats the same broad audio formatter and TMDS field model as DIG5: ISRC, MPEG info, generic packet bytes, HDMI ACR, audio info, IEC 60958 channel status, CRC/ramp/status, packet controls, backend controls, lane enable, and AFMT VBI packet controls.
- DP6 DisplayPort block under visible address-block comment `dce_dc_dio_dp6_dispdec`:
  - Link, stream, MSA, DPHY, CRC, fast training, secondary packet, audio, MSE/MST, MSO, and DSC groups matching the DP5 layout.
  - The range includes the start of `DP6_DP_SEC_CNTL2` through `DP6_DP_SEC_GSP7_SEND_MASK`; remaining `DP6_DP_SEC_CNTL2` masks and later `DP6_DP_SEC_CNTL3+` definitions are outside this chunk.

All field macros use the generated convention `REGISTER__FIELD__SHIFT` for the bit offset and `REGISTER__FIELD_MASK` for the already-positioned bit mask. Common patterns include 8-bit byte lanes at shifts `0x0`, `0x8`, `0x10`, and `0x18`; single-bit control/status flags; 2- to 4-bit packed selectors; and 16-bit timing or line-number halves.

## Control Flow

There is no runtime control flow. At preprocessing/compile time, this header contributes constants that other C files compile into register-access code.

The implied external control flow is:

1. Select a register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`, such as `mmDIG5_AFMT_ISRC1_2`, `mmDP5_DP_LINK_CNTL`, `mmDIG6_DIG_FE_CNTL`, or `mmDP6_DP_SEC_CNTL2`.
2. Read, compose, or modify a 32-bit display hardware register through AMDGPU/DC register helpers.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate or encode a field.
4. Write the resulting register value back, or poll/read status bits where the field represents hardware state.

The chunk itself does not enforce sequencing. Hardware sequencing requirements, locks, waits, and read/modify/write discipline live in the display driver code that includes this header.

## State And Data Model

The state represented here is hardware register state, not C memory state. Each macro describes one field inside a memory-mapped display register for DCN 1.0 display I/O instances 5 and 6.

Important data-shape patterns visible in this range:

- Byte-packed packet payload registers use four 8-bit fields per 32-bit register. Examples include the ISRC payload bytes, generic packet header/body bytes, MPEG info bytes, and IEC 60958 channel-status bytes.
- HDMI and DP packet controls use send, continuation, pending, deadline-missed, any-line, line-number, and enable fields. These can represent both software commands and hardware-generated status.
- DP MSA timing fields pack vertical and horizontal values into low/high 16-bit halves, while sync width and polarity share the same 32-bit register in `DP*_DP_MSA_TIMING_PARAM3`.
- DP MSE/SAT and MSO groups model MST/MSO stream allocation: source IDs, slot counts, update triggers, status mirrors, and secondary-stream enable bitmaps.
- DPHY and CRC fields expose link-training and validation state: lane count, training pattern, symbol patterns, PRBS control, scrambling, CRC enables/results, fast-training status, and HBR2 pattern controls.
- HDMI ACR, audio info, and audio CRC/ramp/status groups model audio transport state for the HDMI/audio formatter path.

Because these are macros only, including the header allocates no objects and mutates no state. State changes happen only when external code uses these constants to read or write the underlying registers.

## Dependencies

This chunk depends structurally on the rest of `dcn_1_0_sh_mask.h` for the file-level include guard and for adjacent register groups that are split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`. Sample paired offsets observed in that file include:

- `mmDIG5_AFMT_ISRC1_2` at `0x257f`, base index `2`.
- `mmDP5_DP_LINK_CNTL` at `0x2608`, base index `2`.
- `mmDIG6_DIG_FE_CNTL` at `0x2668`, base index `2`.
- `mmDP6_DP_SEC_CNTL2` at `0x2753`, base index `2`.

Repository include sites for this generated header include DCN 1.0 resource setup, IRQ service, and GPIO factory/translation code, for example:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c`

Equivalent or near-equivalent field names appear in neighboring generated ASIC headers such as `dce_12_0_sh_mask.h`, `dcn_2_0_0_sh_mask.h`, and `dcn_3_0_0_sh_mask.h`. That duplication indicates this is generated hardware-description data shared across display generations, not hand-authored driver logic.

## Risks And Edge Cases

- The chunk starts with only the final two masks from `DIG5_AFMT_ISRC1_1`; its corresponding shifts and earlier masks are before line 37210.
- The chunk ends inside `DP6_DP_SEC_CNTL2`. It includes all `DP_SEC_GSP*` shifts and masks only through `DP_SEC_GSP7_SEND_MASK`; pending, deadline-missed, any-line, and PPS masks for GSP7 are after line 39655.
- The `*_MASK` constants are already shifted into register position. Callers that shift the mask again, or use unshifted values without pairing with `*__SHIFT`, will encode fields incorrectly.
- Many fields are status or handshake bits, such as pending, taken, send-active, CRC-done, training status, FIFO empty/full, and link status. Writing masks as if every bit is a simple configuration field can clear or disturb hardware state.
- Several control families have tight timing or packet scheduling semantics: HDMI DB control, HDMI/DP generic packet send controls, DP secondary data packet deadlines, MSE SAT update controls, and DPHY training controls. This header does not document ordering, required waits, or legal value transitions.
- The DIG5/DP5 and DIG6/DP6 groups are almost parallel but not interchangeable. Instance-number mistakes can program the wrong display engine while still compiling cleanly because the macros are plain constants.
- Constants use C long literals with `L` suffix while the underlying registers are 32-bit hardware registers. Code should preserve the driver's expected register width and not infer host `long` width semantics from the suffix.
- These generated values are hardware contract data. Manual edits or deduplication across similar blocks risk silent display, audio, HDMI infoframe, DP link, MST, or DSC regressions.

## Unresolved Cross-Chunk References

- `DIG5_AFMT_ISRC1_1` is incomplete in this chunk. Lines before 37210 contain its comment marker, shifts, and masks for `AFMT_UPC_EAN_ISRC0` and `AFMT_UPC_EAN_ISRC1`.
- Earlier DIG5 frontend, HDMI base control/status, and audio packet control groups are before this chunk and are needed for the complete DIG5 register model.
- Later `DP6_DP_SEC_CNTL2` masks and subsequent `DP6_DP_SEC_CNTL3`, `DP6_DP_SEC_CNTL4`, `DP6_DP_SEC_CNTL5`, `DP6_DP_SEC_CNTL6`, `DP6_DP_SEC_CNTL7`, and any following DP6 groups are after line 39655.
- The file's include guard, license, and earlier DCN 1.0 register definitions are outside this range.
- Register address macros, base indices, and address-block base comments are in `dcn_1_0_offset.h`, not in this shift/mask chunk.
- Actual users define the operational behavior: register helper macros, polling loops, packet programming sequences, audio/stream encoder setup, link training, MST/MSO allocation, and IRQ handling are implemented elsewhere in AMDGPU/DC source.

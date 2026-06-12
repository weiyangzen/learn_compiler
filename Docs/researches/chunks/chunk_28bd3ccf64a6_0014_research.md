# Chunk Research: chunk_28bd3ccf64a6_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 32652-35058

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus register and address-block comments. There are no C functions, structs, variables, conditionals, loops, or direct MMIO accesses in this range.

The visible API is the macro namespace consumed by AMDGPU display code through register helper macros that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants. In this tree, `dcn_4_1_0_sh_mask.h` is included by DCN401 resource, IRQ, GPIO, clock-manager, and DMUB source files.

The range contains 2,167 `#define` lines: 1,089 shift definitions and 1,078 mask definitions. It starts in the tail of `DP1_DP_MSO_CNTL1`, after most of that register's shifts and masks, and ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, before the rest of that register's shifts and all later masks.

## APIs And Register Blocks

### DP1 tail

Lines 32652-33060 finish the visible tail of `dcn_dcec_dio_dp1_dispdec`. The first two lines are only the final masks for `DP1_DP_MSO_CNTL1`, covering MSO secondary MPG and ISRC enable nibbles.

The rest of the visible DP1 tail defines:

- `DP1_DP_STEER_FIFO_CNTL`: compressed low-granularity mode and output pixels-per-cycle.
- `DP1_DP_SEC_CNTL2` through `DP1_DP_SEC_CNTL7`: GSP1-GSP7 send, pending, deadline-missed, any-line, PPS, line-number, double-buffer-disable, send-active, and send-in-idle fields.
- `DP1_DP_DB_CNTL`: DP packet double-buffer pending/taken/clear/lock/disable and vupdate double-buffer bits.
- `DP1_DP_MSA_VBID_MISC`: MSA stereo sync and VBID override/line reference fields.
- `DP1_DP_SEC_METADATA_TRANSMISSION`: secondary metadata packet enable, missed, line reference, and line-number fields.
- `DP1_DP_ALPM_CNTL` and `DP1_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`: ALPM enable/status, symbol timing, wakeup/FEC timing, hardware mode, current state, frame/line tracking, and wakeup interrupt fields.
- `DP1_DP_GSP8_CNTL` through `DP1_DP_GSP11_CNTL` and `DP1_DP_GSP_EN_DB_STATUS`: extended GSP8-GSP11 enable/send/line-number/status fields and GSP enable double-buffer pending bits.
- `DP1_DP_STREAM_SYMBOL_COUNT_*`, `DP1_DP_LINK_SYMBOL_COUNT_*`, and `DP1_DP_SYM8_ENC_VID_PANEL_REPLAY_CONTROL`: stream/link symbol counters and panel replay tunneling optimization fields.

These names are the DCN 4.1.0 field layout for the second visible DP stream/link encoder instance in this part of the file.

### DIG1 block

Lines 33061-33911 cover the `dcn_dcec_dio_dig1_dispdec` address block.

The DIG1 display encoder front-end and diagnostics registers include:

- `DIG1_DIG_FE_CNTL`, `DIG1_DIG_FE_CLK_CNTL`, and `DIG1_DIG_FE_EN_CNTL` for source selection, stereo sync, digital bypass, front-end mode, clock enables, soft reset, and front-end enable.
- `DIG1_DIG_OUTPUT_CRC_CNTL` and `DIG1_DIG_OUTPUT_CRC_RESULT` for output CRC selection and result readback.
- `DIG1_DIG_CLOCK_PATTERN`, `DIG1_DIG_TEST_PATTERN`, and `DIG1_DIG_RANDOM_PATTERN_SEED` for test-pattern generation.
- `DIG1_DIG_FIFO_CTRL0` and `DIG1_DIG_FIFO_CTRL1` for FIFO enable/reset, read level, pixel rate, reset-done/error status, calibration, and min/max/overwrite levels.
- `DIG1_DIG_BE_CLK_CNTL`, `DIG1_DIG_BE_CNTL`, and `DIG1_DIG_BE_EN_CNTL` for back-end clock, source/output mode, and enable fields.
- `DIG1_AFMT_CNTL` and `DIG1_DIG_VERSION` for audio formatter state and DIG type.

The HDMI packet/control portion defines field layouts for:

- `DIG1_HDMI_METADATA_PACKET_CONTROL`, `DIG1_HDMI_CONTROL`, `DIG1_HDMI_STATUS`, `DIG1_HDMI_AUDIO_PACKET_CONTROL`, `DIG1_HDMI_ACR_PACKET_CONTROL`, and `DIG1_HDMI_VBI_PACKET_CONTROL`.
- `DIG1_HDMI_INFOFRAME_CONTROL0` and `CONTROL1`.
- `DIG1_HDMI_GENERIC_PACKET_CONTROL0` through `CONTROL10`, including send/continuous/line-reference/update-lock fields, generic packet line fields, missed/deadline fields, double-buffer control, and generic packet line numbers.
- `DIG1_HDMI_GC`, `DIG1_HDMI_DB_CONTROL`, HDMI ACR N/CTS programmed values for 32/44/48 kHz families, and ACR sent-value status registers.

The HDCP and TMDS portion defines:

- `DIG1_HDCP_INT_CONTROL`, `LINK0_STATUS`, `LINK1_STATUS`, `I2C_CONTROL_0`, `I2C_CONTROL_1`, `I2C_STATUS`, `RESET`, `DP_STATUS`, `CLK_CNTL`, and `ENGINE_SELECT`.
- `DIG1_HDCP_RECV_PORT_LOCAL_DATA0` through `LOCAL_DATA20`, exposing BKSV, RI, PJ, AKSV, AINFO, AN, V hash, BCAPS, BSTATUS, and DP BINFO data windows for HDCP link data.
- `DIG1_TMDS_*` control, feedback, stereo sync, sync character, control-bit, DC-balancer, and generated control-symbol registers.

The adjacent `dcn_dcec_dio_dig1_hdcp2_hdcp2_dispdec` address-block comment is present but has no visible field definitions in this chunk.

### DP2 block

Lines 33915-34853 cover a complete visible `dcn_dcec_dio_dp2_dispdec` block. It mirrors the DP stream/link encoder schema for the next DP instance.

The DP2 block provides field macros for:

- Link and stream setup: `DP2_DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_LINK_FRAMING_CNTL`, `DP_HBR2_EYE_PATTERN`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
- PHY training and diagnostics: `DP_DPHY_INTERNAL_CTRL`, `DP_DPHY_CNTL`, training-pattern selection, `DP_DPHY_SYM0` through `SYM2`, 8b/10b control, PRBS, scrambler, CRC enable/control/result, MST CRC control/status, fast training, transfer-unit overflow/size, bit/symbol swap, and HBR2 pattern control.
- Pixel-format double buffering and content-protection link verification: `DP_PIXEL_FORMAT_DB_CNTL` and `DP_CP_LINK_VERIFICATION_PATTERN`.
- Secondary data and audio: `DP_SEC_CNTL`, `DP_SEC_CNTL1` through `CNTL7`, `DP_SEC_FRAMING1` through `FRAMING4`, audio N/M and readback registers, timestamp, packet control, metadata transmission, and GSP8-GSP11 control/status.
- MST/MSA/MSO and timing: `DP_MSE_RATE_CNTL`, `DP_CP_MSE_STATUS`, `DP_MSE_RATE_UPDATE`, `DP_MSE_SAT0` through `SAT2` and status registers, `DP_MSE_LINK_TIMING`, `DP_MSE_MISC_CNTL`, MSA timing parameter registers, `DP_MSO_CNTL`, and `DP_MSO_CNTL1`.
- ALPM and counters: `DP_ALPM_CNTL`, `DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, stream/link symbol counters, and panel replay tunneling optimization fields.

### DIG2 start

Lines 34854-35058 begin the `dcn_dcec_dio_dig2_dispdec` block. The visible part includes the same DIG front-end, FIFO, CRC, test-pattern, and HDMI base controls as DIG1 through the first part of `DIG2_HDMI_GENERIC_PACKET_CONTROL0`.

The chunk includes complete definitions for `DIG2_DIG_FE_CNTL`, `DIG_FE_CLK_CNTL`, `DIG_FE_EN_CNTL`, `DIG_OUTPUT_CRC_*`, `DIG_CLOCK_PATTERN`, `DIG_TEST_PATTERN`, `DIG_RANDOM_PATTERN_SEED`, `DIG_FIFO_CTRL0`, `DIG_FIFO_CTRL1`, `HDMI_METADATA_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_STATUS`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_VBI_PACKET_CONTROL`, and HDMI infoframe controls. It stops after `DIG2_HDMI_GENERIC_PACKET_CONTROL0__HDMI_GENERIC3_SEND__SHIFT`; later generic-packet shifts and masks are outside this chunk.

## Control Flow

There is no executable control flow in this header slice. All behavior is deferred to source files that include this generated header, combine these constants with matching register offsets, and use AMD display register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SE_SF`, `LE_SF`, `HWS_SF`, or IRQ/GPIO table macros.

The field names imply hardware programming flows for DP link setup, PHY training, stream enable/disable, secondary-data packet sending, GSP packet scheduling, MSO/MST allocation, ALPM entry/wakeup, HDMI packet generation, ACR/audio timing, HDCP link status/data handling, TMDS symbol generation, CRC/test-pattern diagnostics, FIFO calibration, and DIG clock/reset sequencing. Ordering, polling, locking, write-one-to-clear behavior, and side effects are not encoded here.

## State

The chunk defines immutable compile-time constants. The mutable state described by those constants lives in DCN hardware registers:

- Configuration state: DIG source selection, clock enables, soft reset, front/back-end enable, DP stream enable, pixel format, MSA/MST/MSO timing, PHY training controls, HDMI scrambling/deep color/Dolby Vision/TMDS fields, packet line numbers, GSP enables, ALPM timing, HDCP clocks/resets, and TMDS generated symbols.
- Status state: DP link status, stream status, FIFO reset/error/calibration, HDMI packet errors, HDCP interrupt/status bits, DP secondary-data pending/deadline/send-active bits, ALPM current state, wakeup interrupt status, link/stream symbol counters, CRC result validity, and MST CRC/fast-training status.
- Interrupt and clear/ack state: DP video-stream disable ack/mask, FIFO overflow ack/mask, fast-training ack/mask, ALPM wakeup interrupt clear/mask, HDMI error ack/mask, HDCP interrupt ack/masks, and DP/GSP double-buffer pending/taken/clear fields.
- Data windows: DP audio M/N values and readbacks, MSE slot allocation table fields, CRC result bytes, HDMI ACR N/CTS values and sent-value readbacks, HDCP receiver-port data, TMDS sync/control patterns, and full-register counters.

The symbols are untyped preprocessor constants, so consumers must pair each `_SHIFT` and `_MASK` with the correct register, instance, and ASIC generation.

## Dependencies

- Depends on the companion DCN 4.1.0 register offset/header definitions for actual register addresses; this `_sh_mask` file only defines bit positions and masks.
- Depends on AMDGPU display register helper conventions that construct names in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Depends on DCN401 resource, IRQ, GPIO, clock-manager, DMUB, link-encoder, stream-encoder, HDCP, HDMI, DP, and ALPM code to apply sequencing and interpret the fields.
- Depends on generated ASIC register specifications. The repeated DP1/DP2 and DIG1/DIG2 schemas indicate this file should be regenerated from authoritative hardware descriptions rather than hand-edited.
- Depends on adjacent chunks for complete boundary registers: the beginning of `DP1_DP_MSO_CNTL1` is before this chunk, and the remainder of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` is after this chunk.

## Risks

- Chunk boundaries are not register boundaries. The first two lines are only trailing masks from `DP1_DP_MSO_CNTL1`, and the last line is only one early shift from `DIG2_HDMI_GENERIC_PACKET_CONTROL0`.
- Repeated instance blocks are easy to confuse. `DP1`/`DP2` and `DIG1`/`DIG2` have highly similar field layouts, so an instance-number typo can compile while targeting the wrong display pipe.
- Generated field names that already contain `MASK` become macros ending in `_MASK_MASK`, such as interrupt-mask fields. Consumers must distinguish the generated suffix from the field's semantic name.
- High-bit and full-width masks such as `0x80000000L` and `0xFFFFFFFFL` are `long` literals representing register bit patterns. Code that treats them as signed arithmetic values could mis-handle sign or width.
- Send, pending, active, deadline-missed, ack, clear, reset, and double-buffer fields likely have hardware side effects. The header cannot enforce safe ordering, polling, or write-one-to-clear semantics.
- HDMI/DP packet, ACR/audio, GSP, HDCP, ALPM, MSO, MST, and PHY-training fields are timing-sensitive. Incorrect values can cause intermittent display, audio, link-training, content-protection, or low-power-state failures rather than immediate build errors.
- Manual edits to this generated header risk desynchronizing shift/mask values from offsets, defaults, other generated register headers, and cross-generation register tables.

## Unresolved Cross-Chunk References

- `DP1_DP_MSO_CNTL1` starts before line 32652. The chunk only includes `DP_MSO_SEC_MPG_ENABLE_MASK` and `DP_MSO_SEC_ISRC_ENABLE_MASK`; all earlier shifts and masks for GSP2-GSP7 enable fields are outside this range.
- Earlier `DP1` link, stream, PHY, MST/MSA/MSO, DSC, and secondary-data base registers are before this chunk and are needed to reconstruct the full DP1 instance.
- The `dcn_dcec_dio_dig1_hdcp2_hdcp2_dispdec` address block is only visible as comments here; any actual HDCP2 register definitions, if present, are outside this visible slice.
- `DIG2_HDMI_GENERIC_PACKET_CONTROL0` continues after line 35058. The remaining generic3 fields, generic4-generic7 fields, and all visible masks for this register are outside this chunk.
- Later DIG2 HDMI generic packet controls, HDMI DB/ACR values, HDCP, TMDS, and DIG version definitions continue after this range.
- Actual runtime usage, sequencing, and locking for these fields must be resolved in AMDGPU display source files that include this generated header.

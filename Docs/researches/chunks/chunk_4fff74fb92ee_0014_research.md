# Chunk Research: chunk_4fff74fb92ee_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 32327-34702

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no C functions, structs, type definitions, runtime branches, or storage objects in the requested range.

The API surface is the macro namespace consumed by AMDGPU display code through generated register access tables. The source file is included by DCN 3.0.2 resource code, and related consumers use field-map macros such as `SE_SF(...)` or `LE_SF(...)` to bind register names and field names to these `*_SHIFT` and `*_MASK` constants.

This range contains 2,174 `#define` lines, 187 register/address-block comments, and 15 blank lines. It begins in the middle of the DP AUX1 block at `DP_AUX1_AUX_DPHY_RX_CONTROL0` and ends in the middle of `DP0_DP_SEC_CNTL`, before that register's remaining masks and later DP secondary-data registers.

## Register API Blocks

### DP AUX1 tail

Lines 32327-32468 finish the visible tail of `dce_dc_dio_dp_aux1_dispdec`. The chunk defines field layouts for:

- `DP_AUX1_AUX_DPHY_RX_CONTROL0` and `DP_AUX1_AUX_DPHY_RX_CONTROL1`: receive window, half-symbol detection, transition filtering, below-threshold detection policy, phase-detect length, threshold, precharge skip, and timeout fields.
- `DP_AUX1_AUX_DPHY_TX_STATUS` and `DP_AUX1_AUX_DPHY_RX_STATUS`: transmit/receive active state and measured half-symbol period fields.
- `DP_AUX1_AUX_GTC_SYNC_CONTROL`, `DP_AUX1_AUX_GTC_SYNC_ERROR_CONTROL`, `DP_AUX1_AUX_GTC_SYNC_CONTROLLER_STATUS`, and `DP_AUX1_AUX_GTC_SYNC_STATUS`: GTC sync enable, impedance-calibration, lock acquire/maintain periods, retry/error thresholds, lock/error/status/ack bits, protocol receive errors, reply byte count, NACK, and master-request status.
- `DP_AUX1_AUX_PHY_WAKE_CNTL`: PHY wake go, pending, priority, and ack bits.

The earlier AUX1 control, software transaction, arbitration, interrupt, status, and data-register fields precede this chunk.

### DP AUX2, AUX3, and AUX4

Lines 32472-33482 define complete repeated address blocks for `dce_dc_dio_dp_aux2_dispdec`, `dce_dc_dio_dp_aux3_dispdec`, and `dce_dc_dio_dp_aux4_dispdec`. Each channel exposes the same generated field API:

- `AUX_CONTROL`: channel enable, reset/reset-done, link-service read/update behavior, HPD disconnect handling, mode detect, HPD select, impedance calibration request enable, test mode, deglitch enable, and spare high bits.
- `AUX_SW_CONTROL`: software transaction go bit, link-service read trigger, start delay, and write byte count.
- `AUX_ARB_CONTROL`: AUX arbitration priority/status, no-queued-go controls, software and DMCU register-use request/pending/done bits. The request and pending names intentionally share the same shift/mask for both software and DMCU paths.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: done/request, timeout state, timeout, overflow, HPD disconnect, partial byte, non-AUX mode, minimum-count violation, invalid stop/sync/start/receive conditions, reply byte count, CP IRQ, arbitration status, update, and update ack fields.
- `AUX_SW_DATA` and `AUX_LS_DATA`: indexed byte access for software and link-service AUX FIFOs.
- `AUX_DPHY_TX_REF_CONTROL`, `AUX_DPHY_TX_CONTROL`, `AUX_DPHY_RX_CONTROL0`, `AUX_DPHY_RX_CONTROL1`, `AUX_DPHY_TX_STATUS`, and `AUX_DPHY_RX_STATUS`: AUX physical-layer timing, transmit precharge, mode-detect delay, receive detection windows/thresholds, timeout length, and TX/RX status fields.
- `AUX_GTC_SYNC_*`: GTC synchronization control, error thresholds, controller status/ack bits, and protocol status.
- `AUX_PHY_WAKE_CNTL`: PHY wake control/status bits.

These macros are the low-level interface used by DP AUX transaction, link-service, GTC sync, HPD interaction, and AUX PHY setup code. The chunk does not encode the sequencing rules, but the field names imply hardware state machines around software transactions, arbitration ownership, interrupt handling, DPHY receive/transmit timing, and GTC synchronization.

### VPG0

Lines 33486-33664 define `dce_dc_dio_dig0_vpg_vpg_dispdec`, the video packet generator field layouts for DIG0:

- `VPG0_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG0_VPG_GENERIC_PACKET_DATA`: indexed generic packet RAM/register access fields.
- `VPG0_VPG_GSP_FRAME_UPDATE_CTRL`: generic stream packet frame-update enable, line-reference, priority, send/pending/deadline status, any-line mode, per-GSP line-reference fields, and line number fields.
- `VPG0_VPG_GSP_IMMEDIATE_UPDATE_CTRL`: immediate-update enable/send/pending/deadline/any-line controls and line-reference/line-number fields for GSP slots.
- `VPG0_VPG_GENERIC_STATUS`: generic status bits, including generic double-buffer update lock.
- `VPG0_VPG_MEM_PWR`: memory power force/disable/status fields.
- `VPG0_VPG_ISRC1_2_ACCESS_CTRL` and `VPG0_VPG_ISRC1_2_DATA`: indexed ISRC packet access.
- `VPG0_VPG_MPEG_INFO0` and `VPG0_VPG_MPEG_INFO1`: MPEG info packet payload byte fields.

These symbols are typically used by stream-encoder paths that program HDMI/DP info packets and generic secondary-data packets.

### AFMT0

Lines 33667-33827 define `dce_dc_dio_dig0_afmt_afmt_dispdec`, the audio formatter field layouts for DIG0:

- `AFMT0_AFMT_VBI_PACKET_CONTROL`, `AFMT0_AFMT_AUDIO_PACKET_CONTROL2`, and `AFMT0_AFMT_AUDIO_PACKET_CONTROL`: audio/VBI packet transmission controls, layout override, send/continue modes, and HBR/audio packet enables.
- `AFMT0_AFMT_AUDIO_INFO0` and `AFMT0_AFMT_AUDIO_INFO1`: channel count, coding type, sample size/frequency, channel allocation, level shift, downmix inhibition, and LFE playback fields.
- `AFMT0_AFMT_60958_0`, `_1`, and `_2`: IEC 60958 channel status, source/category, clock accuracy, copyright, emphasis, CGMS-A, original sampling frequency, word length, and related audio metadata bits.
- `AFMT0_AFMT_AUDIO_CRC_CONTROL` and `AFMT0_AFMT_AUDIO_CRC_RESULT`: CRC enable/continue/result-valid and result byte fields.
- `AFMT0_AFMT_RAMP_CONTROL0` through `_3`: ramp enable and ramp control/data fields.
- `AFMT0_AFMT_STATUS`: audio FIFO overflow/underflow/status and ack bits.
- `AFMT0_AFMT_INFOFRAME_CONTROL0`, `AFMT0_AFMT_AUDIO_SRC_CONTROL`, and `AFMT0_AFMT_MEM_PWR`: infoframe update, audio source select, and AFMT memory power controls.

The visible fields support HDMI/DP audio packet formatting and status reporting, but policy for sample-rate selection, channel layout, and packet cadence is implemented outside this generated header.

### DME0

Lines 33830-33854 define `dce_dc_dio_dig0_dme_dme_dispdec`:

- `DME0_DME_CONTROL`: DME enable/reset, stream source, data source select, and mode select fields.
- `DME0_DME_MEMORY_CONTROL`: DME memory power force/disable/status fields.

The names suggest display metadata engine control and power state configuration. No packet or metadata payload semantics are visible in this chunk.

### DIG0, HDMI, and TMDS

Lines 33857-34477 define `dce_dc_dio_dig0_dispdec`, a broad set of DIG0 front-end/back-end, HDMI, and TMDS register field macros:

- `DIG0_DIG_FE_CNTL`: front-end source select, symclk gating, clock enable, swap, TMDS/DP mode select, DIG start, pixel doubling, stereo sync, and generic DP mode controls.
- `DIG0_DIG_OUTPUT_CRC_CNTL` and `DIG0_DIG_OUTPUT_CRC_RESULT`: output CRC control/result fields.
- `DIG0_DIG_CLOCK_PATTERN`, `DIG0_DIG_TEST_PATTERN`, and `DIG0_DIG_RANDOM_PATTERN_SEED`: test/random pattern controls.
- `DIG0_DIG_FIFO_STATUS`: FIFO error/status, FIFO level, overflow/underflow ack/mask, and stream disable status fields.
- `DIG0_HDMI_METADATA_PACKET_CONTROL`: metadata line, line-reference, send, pending, deadline, and priority fields.
- `DIG0_HDMI_CONTROL` and `DIG0_HDMI_STATUS`: HDMI packet generation version, keepout, deep color enable/depth, scrambling, clock channel rate, HDMI disable, null-packet behavior, clocks-per-character, pixel-data period, and control-period state.
- `DIG0_HDMI_AUDIO_PACKET_CONTROL`, `DIG0_HDMI_ACR_PACKET_CONTROL`, `DIG0_HDMI_VBI_PACKET_CONTROL`, `DIG0_HDMI_INFOFRAME_CONTROL0`, and `DIG0_HDMI_INFOFRAME_CONTROL1`: audio, ACR, VBI, infoframe, and update controls.
- `DIG0_HDMI_GENERIC_PACKET_CONTROL0`, `_5`, `_6`, and `_10`: rich per-packet controls for generic packets 0-3 and 4-7, including send, continue, line, line-reference, priority, send-pending, deadline, and any-line fields.
- `DIG0_HDMI_GENERIC_PACKET_CONTROL1` through `_4` and `_7` through `_9`: generic packet line fields.
- `DIG0_HDMI_DB_CONTROL`: double-buffer selection and update control across ACP, ISRC, VBI, infoframe, generic packets, GCP, ACR, metadata, AMP, and VTEM.
- `DIG0_HDMI_ACR_32_0`, `_32_1`, `_44_0`, `_44_1`, `_48_0`, `_48_1`, `DIG0_HDMI_ACR_STATUS_0`, and `_1`: ACR CTS/N values and sent-value readbacks.
- `DIG0_AFMT_CNTL`, `DIG0_DIG_BE_CNTL`, `DIG0_DIG_BE_EN_CNTL`, `DIG0_TMDS_CNTL`, `DIG0_TMDS_CONTROL_CHAR`, `DIG0_TMDS_CONTROL0_FEEDBACK`, `DIG0_TMDS_STEREOSYNC_CTL_SEL`, `DIG0_TMDS_SYNC_CHAR_PATTERN_*`, `DIG0_TMDS_CTL_BITS`, `DIG0_TMDS_DCBALANCER_CONTROL`, `DIG0_TMDS_SYNC_DCBALANCE_CHAR`, `DIG0_TMDS_CTL0_1_GEN_CNTL`, `DIG0_TMDS_CTL2_3_GEN_CNTL`, `DIG0_DIG_VERSION`, `DIG0_DIG_LANE_ENABLE`, and `DIG0_FORCE_DIG_DISABLE`: DIG back-end enable/source, lane enable, TMDS control characters, data balance, sync characters, generated control symbols, version, and forced disable fields.

Consumer search shows `DIG0_HDMI_CONTROL` and related fields are mapped by stream-encoder headers such as `dce_stream_encoder.h`, `dcn10_stream_encoder.h`, and `dcn32_dio_stream_encoder.h`, indicating these generated macros participate in the generic stream-encoder register abstraction rather than being called directly.

### DP0 start

Lines 34480-34702 begin `dce_dc_dio_dp0_dispdec`:

- `DP0_DP_LINK_CNTL`: DP link training complete, phy enable, active, and stream enable fields.
- `DP0_DP_PIXEL_FORMAT`, `DP0_DP_MSA_COLORIMETRY`, and `DP0_DP_CONFIG`: pixel encoding/depth/format and configuration fields.
- `DP0_DP_VID_STREAM_CNTL`, `DP0_DP_STEER_FIFO`, `DP0_DP_MSA_MISC`, `DP0_DP_VID_TIMING`, `DP0_DP_VID_N`, `DP0_DP_VID_M`, `DP0_DP_LINK_FRAMING_CNTL`, `DP0_DP_HBR2_EYE_PATTERN`, `DP0_DP_VID_MSA_VBID`, and `DP0_DP_VID_INTERRUPT_CNTL`: stream enable/status, MSA timing/color/VBID fields, video M/N generation, link framing, HBR2 eye pattern, steering/TU FIFO overflow status/ack/mask, and stream-disable interrupt handling.
- `DP0_DP_DPHY_CNTL`, `DP0_DP_DPHY_TRAINING_PATTERN_SEL`, `DP0_DP_DPHY_SYM0`, `_SYM1`, `_SYM2`, `DP0_DP_DPHY_8B10B_CNTL`, `DP0_DP_DPHY_PRBS_CNTL`, `DP0_DP_DPHY_SCRAM_CNTL`, `DP0_DP_DPHY_CRC_EN`, `DP0_DP_DPHY_CRC_CNTL`, `DP0_DP_DPHY_CRC_RESULT`, `DP0_DP_DPHY_CRC_MST_CNTL`, `DP0_DP_DPHY_CRC_MST_STATUS`, `DP0_DP_DPHY_FAST_TRAINING`, and `DP0_DP_DPHY_FAST_TRAINING_STATUS`: DP physical-layer control, FEC status, training pattern, symbol injection, 8b/10b, PRBS, scrambler, CRC, MST CRC phase status, and fast-training controls/status.
- `DP0_DP_SEC_CNTL`: the chunk includes the shift definitions through `DP_SEC_GSP4_ENABLE__SHIFT` and the first masks through `DP_SEC_MPG_ENABLE_MASK` at line 34702. Remaining GSP5-GSP7 shift/mask definitions and subsequent DP secondary-data controls continue after this range.

Stream-encoder consumer headers map `DP0_DP_SEC_CNTL` fields for secondary-data packet enables, including stream, ASP, ATP, AIP, ACM, GSP, and MPG enables. This chunk only captures the beginning of that DP0 secondary-data API.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, selects a generated register instance, and reads or writes fields using the paired shift/mask macros.

The implicit control flows represented by the field names include:

- DP AUX transaction flow: enable/reset channel, arbitrate register ownership, start software transactions, inspect done/request/error/status fields, acknowledge interrupts, and program DPHY/GTC timing.
- VPG/HDMI generic packet flow: program packet RAM/data fields, set frame or immediate update mode, trigger sends, poll/send-pending/deadline status, and coordinate double-buffer updates.
- AFMT audio flow: configure audio info/channel status packets, enable packet generation, monitor FIFO status and CRC result fields.
- DIG/HDMI/TMDS flow: choose front-end source and output mode, enable HDMI/deep color/scrambling/TMDS controls, program ACR and packet controls, and observe FIFO or HDMI state fields.
- DP link flow: enable PHY/link/stream, program video timing/M/N/MSA/framing, configure DPHY training/scrambling/CRC/FEC/fast training, and enable secondary-data packet streams.

All ordering constraints, polling loops, interrupt ack semantics, and hardware side effects are external to this file.

## State

The chunk defines immutable compile-time constants, not runtime state. The state represented by those constants falls into several categories:

- Configuration fields: channel enables, reset bits, HPD select, packet enables, timing windows, source selects, color/depth/format selection, clock/channel-rate controls, DPHY training, PRBS/scrambler/CRC controls, and memory power controls.
- Live status fields: AUX TX/RX state, GTC lock/errors, send-pending, deadline missed, HDMI status, FIFO level/status, link active, FEC active, CRC result-valid, and fast-training state.
- Sticky interrupt or error fields: AUX done/error interrupt fields, FIFO overflow/underflow, stream-disable interrupt, GTC critical/potential/definite error flags, and fast-training complete occurred.
- Ack/clear fields: generated `*_ACK` symbols and status ack bits for AUX, GTC sync, FIFO, stream-disable, CRC MST phase error, and fast-training completion.
- Indexed data windows: AUX software/link-service data, VPG generic packet data, ISRC data, and MPEG/audio payload byte fields.

Because field layouts are exposed as macros, there is no compiler-enforced type checking. Correctness depends on consumers pairing each field macro with the matching register and ASIC generation.

## Dependencies

- Depends on sibling generated address/register headers for DCN 3.0.2. These shift/mask macros are useful only when paired with matching register offset macros and register-access helper code.
- Depends on AMDGPU DC register helper conventions that look up `REG_FIELD__SHIFT` and `REG_FIELD_MASK` names, often via token-pasting in macros such as `SE_SF` and `LE_SF`.
- Depends on source files under AMD display DC/DIO/resource code that include `dcn/dcn_3_0_2_sh_mask.h`; `dcn302_resource.c` includes this file directly.
- Depends on hardware register specifications for DCN 3.0.2. The file appears generated, and its repeated AUX/VPG/DIG/DP patterns should stay synchronized with ASIC XML/header-generation inputs.
- Depends on adjacent chunks for complete register blocks at both boundaries: earlier AUX1 fields before line 32327 and later `DP0_DP_SEC_CNTL`/secondary-data fields after line 34702.

## Risks

- Partial chunk boundaries: the report starts inside AUX1 and ends inside `DP0_DP_SEC_CNTL`, so this chunk alone cannot validate complete per-register field coverage for those boundary blocks.
- Repeated-channel copy/generation risk: AUX2, AUX3, and AUX4 are structurally identical. A one-channel shift or mask mismatch would compile normally but break only a specific connector/AUX channel.
- Semantic aliases: AUX arbitration request and pending fields share identical shift/mask values. This may be intentional read/write naming, but careless consumers could treat them as independent bits.
- `_MASK_MASK` names are generated for hardware fields named `*_MASK`. Driver code must distinguish the macro suffix from the semantic interrupt-mask field name.
- High-bit masks such as `0x80000000L` and full-byte/high-word masks rely on unsigned-style register operations. Misuse in signed arithmetic or nonstandard helper code could cause sign-extension bugs.
- Hardware side effects are invisible. Ack, clear, reset, pending, and send bits may be write-one-to-clear, self-clearing, sticky, or ordered relative to other fields; this header cannot document or enforce those behaviors.
- Packet timing and double-buffer fields are latency/order sensitive. Incorrect masks in HDMI/VPG/AFMT/DP secondary-data paths could manifest as missing infoframes, bad audio metadata, bad ACR values, or intermittent link-training/display issues rather than build failures.
- Manual edits are risky because the file is generated and wide. Regeneration from authoritative hardware data is safer than localized hand changes.

## Unresolved Cross-Chunk References

- Earlier `DP_AUX1_AUX_CONTROL`, `DP_AUX1_AUX_SW_CONTROL`, `DP_AUX1_AUX_ARB_CONTROL`, `DP_AUX1_AUX_INTERRUPT_CONTROL`, `DP_AUX1_AUX_SW_STATUS`, `DP_AUX1_AUX_LS_STATUS`, `DP_AUX1_AUX_SW_DATA`, `DP_AUX1_AUX_LS_DATA`, `DP_AUX1_AUX_DPHY_TX_REF_CONTROL`, and `DP_AUX1_AUX_DPHY_TX_CONTROL` fields are outside this chunk.
- The end of `DP0_DP_SEC_CNTL` is outside this chunk. Lines after 34702 provide at least `DP_SEC_GSP5_ENABLE`, `DP_SEC_GSP6_ENABLE`, and `DP_SEC_GSP7_ENABLE` shift/mask definitions, followed by later DP0 secondary-data control registers.
- Complete DP0 behavior requires later DP secondary-data, MST, link-training, and related DP register blocks not present in this range.
- Exact runtime call sites and sequencing for AUX, VPG, AFMT, HDMI/TMDS, and DP0 programming are outside this generated header and must be resolved in AMDGPU display DIO/link/stream encoder sources.
- Matching DCN 3.0.2 register offset/default headers are outside this chunk; this report cannot prove that every shift/mask macro has a matching register address macro.

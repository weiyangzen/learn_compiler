# Chunk Research: chunk_64e12685f0d1_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 32320-34766

## Scope

This chunk is part of a generated AMD DCN 1.0 ASIC register shift/mask header. It contains only preprocessor constants, not executable functions. The visible API is a large set of `#define` symbols naming bit shifts and masks for display engine registers in the DIO/DIG/DP blocks.

The chunk starts in the middle of `DIG1_AFMT_VBI_PACKET_CONTROL1`, covers the complete `dce_dc_dio_dp1_dispdec` block, the complete visible `dce_dc_dio_dig2_dispdec` block, the complete `dce_dc_dio_dp2_dispdec` block, and begins the `dce_dc_dio_dig3_dispdec` block through the shift fields of `DIG3_AFMT_60958_0`. It ends before the corresponding `DIG3_AFMT_60958_0` mask fields.

## APIs Defined In This Chunk

The API surface is C preprocessor symbols of the form:

- `<REGISTER>__<FIELD>__SHIFT`, giving the field start bit.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned field mask.

There are 2162 visible `#define` lines in this line range, grouped by display instance prefix:

- `DIG1`: 56 defines, all from the tail of `DIG1_AFMT_VBI_PACKET_CONTROL1`.
- `DP1`: 496 defines for `dce_dc_dio_dp1_dispdec`.
- `DIG2`: 702 defines for `dce_dc_dio_dig2_dispdec`.
- `DP2`: 496 defines for `dce_dc_dio_dp2_dispdec`.
- `DIG3`: 412 defines for the beginning of `dce_dc_dio_dig3_dispdec`.

### `DIG1_AFMT_VBI_PACKET_CONTROL1` tail

The first lines expose the remaining generic packet update fields for DIG1 AFMT VBI packet control. For generic packets 2 through 7, each packet has frame-update, frame-update-pending, immediate-update, and immediate-update-pending shifts. The chunk also includes masks for generic packets 0 through 7. The missing beginning of this register, including the comment header and generic 0/1 shift fields, is immediately before the chunk.

### DP1 DisplayPort block

The `dce_dc_dio_dp1_dispdec` block defines DP1 register fields for link setup, video stream setup, PHY training, secondary-data transport, multi-stream transport, and miscellaneous DisplayPort features.

Major covered register groups include:

- Link and stream control: `DP1_DP_LINK_CNTL`, `DP1_DP_PIXEL_FORMAT`, `DP1_DP_MSA_COLORIMETRY`, `DP1_DP_CONFIG`, `DP1_DP_VID_STREAM_CNTL`, `DP1_DP_LINK_FRAMING_CNTL`, `DP1_DP_VID_MSA_VBID`, `DP1_DP_VID_INTERRUPT_CNTL`, `DP1_DP_MSA_VBID_MISC`.
- Timing and M/N programming: `DP1_DP_VID_TIMING`, `DP1_DP_VID_N`, `DP1_DP_VID_M`, and `DP1_DP_MSA_TIMING_PARAM1` through `PARAM4`.
- PHY and training controls: `DP1_DP_DPHY_CNTL`, `DP1_DP_DPHY_TRAINING_PATTERN_SEL`, `DP1_DP_DPHY_SYM0` through `SYM2`, `DP1_DP_DPHY_8B10B_CNTL`, `DP1_DP_DPHY_PRBS_CNTL`, `DP1_DP_DPHY_SCRAM_CNTL`, `DP1_DP_DPHY_FAST_TRAINING`, `DP1_DP_DPHY_FAST_TRAINING_STATUS`, `DP1_DP_DPHY_BS_SR_SWAP_CNTL`, and `DP1_DP_DPHY_HBR2_PATTERN_CONTROL`.
- CRC and status: `DP1_DP_STEER_FIFO`, `DP1_DP_DPHY_CRC_EN`, `DP1_DP_DPHY_CRC_CNTL`, `DP1_DP_DPHY_CRC_RESULT`, `DP1_DP_DPHY_CRC_MST_CNTL`, and `DP1_DP_DPHY_CRC_MST_STATUS`.
- Secondary-data/audio packet controls: `DP1_DP_SEC_CNTL`, `DP1_DP_SEC_CNTL1` through `CNTL7`, `DP1_DP_SEC_FRAMING1` through `FRAMING4`, `DP1_DP_SEC_AUD_N`, `DP1_DP_SEC_AUD_M`, readback variants, `DP1_DP_SEC_TIMESTAMP`, and `DP1_DP_SEC_PACKET_CNTL`.
- Multi-stream transport and slice allocation: `DP1_DP_MSE_RATE_CNTL`, `DP1_DP_MSE_RATE_UPDATE`, `DP1_DP_MSE_SAT0` through `SAT2`, status variants, `DP1_DP_MSE_SAT_UPDATE`, `DP1_DP_MSE_LINK_TIMING`, `DP1_DP_MSE_MISC_CNTL`, `DP1_DP_MSO_CNTL`, and `DP1_DP_MSO_CNTL1`.
- Compression and double-buffer control: `DP1_DP_DSC_CNTL` and `DP1_DP_DB_CNTL`.

### DIG2 HDMI/AFMT/TMDS block

The `dce_dc_dio_dig2_dispdec` block defines the second digital encoder's front-end, HDMI, audio formatter, and TMDS fields.

Major covered register groups include:

- DIG front/back end and diagnostics: `DIG2_DIG_FE_CNTL`, `DIG2_DIG_OUTPUT_CRC_CNTL`, `DIG2_DIG_OUTPUT_CRC_RESULT`, `DIG2_DIG_CLOCK_PATTERN`, `DIG2_DIG_TEST_PATTERN`, `DIG2_DIG_RANDOM_PATTERN_SEED`, `DIG2_DIG_FIFO_STATUS`, `DIG2_DIG_BE_CNTL`, `DIG2_DIG_BE_EN_CNTL`, `DIG2_DIG_VERSION`, and `DIG2_DIG_LANE_ENABLE`.
- HDMI control and packet scheduling: `DIG2_HDMI_CONTROL`, `DIG2_HDMI_STATUS`, `DIG2_HDMI_AUDIO_PACKET_CONTROL`, `DIG2_HDMI_ACR_PACKET_CONTROL`, `DIG2_HDMI_VBI_PACKET_CONTROL`, `DIG2_HDMI_INFOFRAME_CONTROL0/1`, `DIG2_HDMI_GENERIC_PACKET_CONTROL0/1/2/3`, `DIG2_HDMI_DB_CONTROL`, and `DIG2_HDMI_GC`.
- Audio clock regeneration and status: `DIG2_HDMI_ACR_32_0/1`, `DIG2_HDMI_ACR_44_0/1`, `DIG2_HDMI_ACR_48_0/1`, and `DIG2_HDMI_ACR_STATUS_0/1`.
- Audio formatter payloads: `DIG2_AFMT_MPEG_INFO0/1`, `DIG2_AFMT_GENERIC_HDR`, `DIG2_AFMT_GENERIC_0` through `GENERIC_7`, `DIG2_AFMT_AUDIO_INFO0/1`, `DIG2_AFMT_60958_0/1/2`, `DIG2_AFMT_AUDIO_PACKET_CONTROL`, `DIG2_AFMT_AUDIO_PACKET_CONTROL2`, `DIG2_AFMT_AUDIO_SRC_CONTROL`, and `DIG2_AFMT_CNTL`.
- ISRC and CRC: `DIG2_AFMT_ISRC1_0` through `ISRC1_4`, `DIG2_AFMT_ISRC2_0` through `ISRC2_3`, `DIG2_AFMT_AUDIO_CRC_CONTROL`, and `DIG2_AFMT_AUDIO_CRC_RESULT`.
- AFMT packet status/control: `DIG2_AFMT_INTERRUPT_STATUS`, `DIG2_AFMT_STATUS`, `DIG2_AFMT_VBI_PACKET_CONTROL`, `DIG2_AFMT_VBI_PACKET_CONTROL1`, and `DIG2_AFMT_INFOFRAME_CONTROL0`.
- TMDS: `DIG2_TMDS_CNTL`, `DIG2_TMDS_CONTROL_CHAR`, `DIG2_TMDS_CONTROL0_FEEDBACK`, `DIG2_TMDS_STEREOSYNC_CTL_SEL`, `DIG2_TMDS_SYNC_CHAR_PATTERN_0_1`, `DIG2_TMDS_SYNC_CHAR_PATTERN_2_3`, `DIG2_TMDS_CTL_BITS`, `DIG2_TMDS_DCBALANCER_CONTROL`, `DIG2_TMDS_CTL0_1_GEN_CNTL`, and `DIG2_TMDS_CTL2_3_GEN_CNTL`.

### DP2 DisplayPort block

The `dce_dc_dio_dp2_dispdec` block mirrors the DP1 register groups with `DP2_` prefixes. It defines the same categories of link, stream, PHY, CRC, secondary-data, MST/MSO, DSC, double-buffer, and MSA/VBID fields for the second DisplayPort display instance.

The field names and bit positions are structurally parallel to DP1 in this chunk. Consumers that generate per-instance tables or macros can treat DP1 and DP2 as repeated hardware instances, while still using the prefix-specific symbol names emitted by this header.

### DIG3 HDMI/AFMT beginning

The `dce_dc_dio_dig3_dispdec` block begins near the end of the chunk and mirrors the earlier DIG2 groups for the third digital encoder. The visible portion covers:

- DIG front-end and diagnostics: `DIG3_DIG_FE_CNTL`, `DIG3_DIG_OUTPUT_CRC_CNTL`, `DIG3_DIG_OUTPUT_CRC_RESULT`, `DIG3_DIG_CLOCK_PATTERN`, `DIG3_DIG_TEST_PATTERN`, `DIG3_DIG_RANDOM_PATTERN_SEED`, and `DIG3_DIG_FIFO_STATUS`.
- HDMI control and packet scheduling: `DIG3_HDMI_CONTROL`, `DIG3_HDMI_STATUS`, `DIG3_HDMI_AUDIO_PACKET_CONTROL`, `DIG3_HDMI_ACR_PACKET_CONTROL`, `DIG3_HDMI_VBI_PACKET_CONTROL`, `DIG3_HDMI_INFOFRAME_CONTROL0/1`, `DIG3_HDMI_GENERIC_PACKET_CONTROL0/1/2/3`, `DIG3_HDMI_DB_CONTROL`, and `DIG3_HDMI_GC`.
- Audio formatter packet payloads through `DIG3_AFMT_AUDIO_INFO1`: MPEG info, generic header/data bytes, ISRC groups, ACR constants/status, and audio-info fields.
- The chunk ends inside `DIG3_AFMT_60958_0` after defining IEC 60958 channel-status shift constants.

## Control Flow

There is no runtime control flow. The only ordering is preprocessor declaration order:

- Comment lines introduce hardware address blocks and register names.
- For each register, `_SHIFT` constants appear first, followed by corresponding `_MASK` constants.
- Repeated hardware instances are emitted as repeated macro groups with different prefixes, for example `DP1_` versus `DP2_`, and `DIG2_` versus `DIG3_`.

Driver code that includes this header supplies the actual control flow by selecting register-address macros from companion headers and combining them with these shift/mask constants for read-modify-write operations.

## State And Data Effects

This header chunk has no direct state effects. It defines compile-time constants only.

The represented hardware state includes display link and packet-programming state:

- DP stream enable/status, lane count, pixel format, link framing, M/N timing, MSA/VBID placement, and interrupt bits.
- DPHY training patterns, PRBS/scrambling, CRC enable/status, fast training, lane symbol selection, and HBR2-related pattern controls.
- DP secondary-data and audio timestamp/N/M packet controls.
- MST/MSO allocation, timing, and status controls.
- HDMI packet transmission, infoframe, generic packet, audio packet, ACR, GC, VBI, and double-buffer controls.
- AFMT audio metadata, IEC 60958 channel status, MPEG/generic payload bytes, ISRC payloads, CRC control/status, and VBI packet update controls.
- TMDS serializer/control-symbol and DC balancer settings for DIG2.

Because these constants map directly to memory-mapped hardware registers, incorrect values can change hardware behavior even though the chunk itself is declarative.

## Dependencies

This chunk depends on the broader generated ASIC register header family:

- Companion address headers provide register offsets. This file only provides field shifts and masks.
- Driver helper macros/functions elsewhere are expected to combine `_SHIFT` and `_MASK` values when preparing register values.
- The naming convention ties this file to AMD DCN 1.0 display hardware blocks: DIO, DIG, DP, HDMI, AFMT, TMDS, MST/MSO, and DSC.
- The line range relies on neighboring chunks for complete register definitions at both boundaries.

No local C types, structs, functions, or external libraries are declared in this chunk.

## Risks

- The chunk is generated-style data. Manual edits risk mismatching silicon documentation or diverging from generated companion headers.
- Field masks are already shifted into register position. Treating them as unshifted widths would corrupt read-modify-write logic.
- Several fields are status, pending, interrupt, or acknowledge bits. Callers must know from hardware documentation whether a bit is read-only, write-one-to-clear, sticky, or ordinary read/write; this header does not encode access semantics.
- Repeated instances are nearly identical but prefix-specific. Copying a `DP1_` or `DIG2_` symbol into `DP2_` or `DIG3_` code can silently target the wrong register instance at compile time if the address macro also differs.
- The report line range starts and ends inside register groups, so merged per-file documentation must not infer that the visible boundary definitions are complete.

## Unresolved Cross-Chunk References

- `DIG1_AFMT_VBI_PACKET_CONTROL1` begins before line 32320. Lines 32312-32319 contain the missing generic 0/1 shift fields and line 32311 contains the register comment. This chunk includes the rest of that register's shifts and all visible masks.
- `DIG3_AFMT_60958_0` continues after line 34766. Lines 34767-34776 contain the corresponding masks for the shift fields visible at the end of this chunk.
- The remainder of the `DIG3` block, including later AFMT CRC/status/control, TMDS, lane, and VBI packet-control registers, is outside this chunk.
- Address definitions for the named registers are not in this line range and must be resolved from companion register offset headers or adjacent file sections.

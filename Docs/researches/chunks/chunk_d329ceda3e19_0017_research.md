# Chunk Research: chunk_d329ceda3e19_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 39598-42024

## Scope

This chunk is a middle slice of the generated DCN 2.1.0 ASIC register shift/mask header. It contains C preprocessor constants only; there are no functions, structs, enums, executable statements, or local algorithms.

The requested range starts inside the `DP2_DP_SEC_FRAMING4` field definitions, after several shift macros for that register were defined in the previous chunk. It ends inside the `DIG4_AFMT_60958_1` field definitions, before the remaining shift and mask macros for that register appear in the following chunk.

Within the requested line range there are 2,166 visible `#define` lines: 1,082 `__SHIFT` macros and 1,084 `_MASK` macros. The mask count is higher because the range starts with tail masks for `DP2_DP_SEC_FRAMING4`, while the range also ends after two shift macros for `DIG4_AFMT_60958_1`.

## APIs And Data Defined

This chunk exports register bitfield metadata through preprocessor macros. The macro naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for the field least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask, normally using an `L` integer suffix.

The first visible section completes and extends the `DP2_*` DisplayPort instance:

- `DP2_DP_SEC_FRAMING4` tail fields for SST SDP splitting, secondary-data collision status/ack, and audio mute state.
- `DP2_DP_SEC_AUD_N`, `DP2_DP_SEC_AUD_N_READBACK`, `DP2_DP_SEC_AUD_M`, and `DP2_DP_SEC_AUD_M_READBACK` for 24-bit audio clock values.
- `DP2_DP_SEC_TIMESTAMP` and `DP2_DP_SEC_PACKET_CNTL` for secondary packet timestamp mode and audio sample packet metadata such as coding type, priority, version, and channel-count override.
- `DP2_DP_MSE_RATE_CNTL`, `DP2_DP_MSE_RATE_UPDATE`, `DP2_DP_MSE_SAT0` through `DP2_DP_MSE_SAT2`, `DP2_DP_MSE_SAT_UPDATE`, `DP2_DP_MSE_LINK_TIMING`, and `DP2_DP_MSE_MISC_CNTL` for MST/MSE stream allocation, rate, update, link timing, blank code, timestamp mode, and zero-encoder controls.
- `DP2_DP_DPHY_BS_SR_SWAP_CNTL`, `DP2_DP_DPHY_HBR2_PATTERN_CONTROL`, and `DP2_DP_MSE_SAT*_STATUS` for DPHY support and MSE allocation readback/status.
- `DP2_DP_MSA_TIMING_PARAM1` through `DP2_DP_MSA_TIMING_PARAM4` for DisplayPort main-stream timing totals, starts, sync widths/polarities, and active size.
- `DP2_DP_MSO_CNTL`, `DP2_DP_MSO_CNTL1`, `DP2_DP_DSC_CNTL`, and `DP2_DP_DSC_BYTES_PER_PIXEL` for multi-stream output and Display Stream Compression settings.
- `DP2_DP_SEC_CNTL2` through `DP2_DP_SEC_CNTL7` for generic secondary packet send, pending, deadline, any-line, line-number, active, and idle-send fields.
- `DP2_DP_DB_CNTL`, `DP2_DP_MSA_VBID_MISC`, `DP2_DP_SEC_METADATA_TRANSMISSION`, and `DP2_DP_ALPM_CNTL` for double-buffer coordination, VBID/MSA overrides, metadata packet scheduling, and link sleep/standby controls.

The next address block, `dce_dc_dio_dig3_dispdec`, defines `DIG3_*` digital encoder, HDMI, AFMT audio, and TMDS fields:

- Digital frontend/backend and status groups: `DIG3_DIG_FE_CNTL`, `DIG3_DIG_OUTPUT_CRC_CNTL`, `DIG3_DIG_OUTPUT_CRC_RESULT`, `DIG3_DIG_CLOCK_PATTERN`, `DIG3_DIG_TEST_PATTERN`, `DIG3_DIG_RANDOM_PATTERN_SEED`, `DIG3_DIG_FIFO_STATUS`, `DIG3_DIG_BE_CNTL`, `DIG3_DIG_BE_EN_CNTL`, `DIG3_DIG_VERSION`, `DIG3_DIG_LANE_ENABLE`, and `DIG3_FORCE_DIG_DISABLE`.
- HDMI packet and link groups: `DIG3_HDMI_METADATA_PACKET_CONTROL`, `DIG3_HDMI_CONTROL`, `DIG3_HDMI_STATUS`, `DIG3_HDMI_AUDIO_PACKET_CONTROL`, `DIG3_HDMI_ACR_PACKET_CONTROL`, `DIG3_HDMI_VBI_PACKET_CONTROL`, `DIG3_HDMI_INFOFRAME_CONTROL0/1`, `DIG3_HDMI_GENERIC_PACKET_CONTROL0` through `5`, `DIG3_HDMI_GC`, and fixed-rate ACR/status pairs such as `DIG3_HDMI_ACR_32_*`, `44_*`, `48_*`, and `STATUS_*`.
- AFMT payload groups: `DIG3_AFMT_AUDIO_PACKET_CONTROL2`, `DIG3_AFMT_ISRC1_*`, `DIG3_AFMT_ISRC2_*`, `DIG3_AFMT_MPEG_INFO*`, `DIG3_AFMT_GENERIC_HDR`, `DIG3_AFMT_GENERIC_0` through `7`, `DIG3_AFMT_AUDIO_INFO*`, `DIG3_AFMT_60958_*`, `DIG3_AFMT_AUDIO_CRC_*`, `DIG3_AFMT_RAMP_CONTROL*`, `DIG3_AFMT_STATUS`, `DIG3_AFMT_AUDIO_PACKET_CONTROL`, `DIG3_AFMT_VBI_PACKET_CONTROL*`, `DIG3_AFMT_INFOFRAME_CONTROL0`, `DIG3_AFMT_AUDIO_SRC_CONTROL`, and `DIG3_AFMT_CNTL`.
- TMDS groups: `DIG3_TMDS_CNTL`, `DIG3_TMDS_CONTROL_CHAR`, `DIG3_TMDS_CONTROL0_FEEDBACK`, `DIG3_TMDS_STEREOSYNC_CTL_SEL`, `DIG3_TMDS_SYNC_CHAR_PATTERN_*`, `DIG3_TMDS_CTL_BITS`, `DIG3_TMDS_DCBALANCER_CONTROL`, `DIG3_TMDS_SYNC_DCBALANCE_CHAR`, and `DIG3_TMDS_CTL0_1_GEN_CNTL` / `DIG3_TMDS_CTL2_3_GEN_CNTL`.

The following address block, `dce_dc_dio_dp3_dispdec`, mirrors the DisplayPort surface for `DP3_*`:

- Link/video setup groups such as `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_MSA_COLORIMETRY`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_MSA_MISC`, `DP3_DP_VID_TIMING`, `DP3_DP_VID_N`, `DP3_DP_VID_M`, `DP3_DP_LINK_FRAMING_CNTL`, `DP3_DP_HBR2_EYE_PATTERN`, `DP3_DP_VID_MSA_VBID`, and `DP3_DP_VID_INTERRUPT_CNTL`.
- DPHY training, symbol, scrambling, PRBS, CRC, MST CRC, and fast-training groups.
- Secondary packet, MSE/MST, MSA timing, MSO, DSC, DB, metadata, VBID, and ALPM groups equivalent in shape to the visible `DP2_*` groups.

The final visible block starts `dce_dc_dio_dig4_dispdec` and covers the first half of `DIG4_*` HDMI/AFMT definitions:

- Digital frontend, output CRC, clock/test pattern, random pattern, and FIFO status.
- HDMI metadata, control/status, audio, ACR, VBI, infoframe, generic packet, and GCP controls.
- AFMT audio packet layout/channel/stream controls, ISRC payload byte fields, HDMI DB and DME controls, MPEG info, generic packet header/body bytes, generic packet line controls, ACR N/CTS/status registers, audio infoframes, and `DIG4_AFMT_60958_0`.
- The chunk ends after `DIG4_AFMT_60958_1__AFMT_60958_CS_WORD_LENGTH__SHIFT` and `DIG4_AFMT_60958_1__AFMT_60958_CS_ORIGINAL_SAMPLING_FREQUENCY__SHIFT`.

## Control Flow

There is no direct runtime control flow in this chunk. All definitions are compile-time constants.

The implicit consumer flow is:

1. Driver code selects a hardware instance, such as `DP2`, `DIG3`, `DP3`, or `DIG4`.
2. It combines register address macros from sibling generated headers with this chunk's shift and mask macros.
3. Register helper code shifts, masks, writes, or extracts fields from memory-mapped display registers.
4. Hardware side effects then occur in the display engine, such as enabling video streams, programming DisplayPort packet timing, scheduling HDMI/AFMT packets, acknowledging status bits, configuring TMDS patterns, or reading CRC/status values.

Because the chunk itself only declares macros, it performs no branching, no loops, no I/O, no locking, and no validation.

## State And Data Effects

The macros introduce no storage and do not mutate state. Their practical effect appears only when consuming code uses them to access display hardware registers.

The visible fields describe state for:

- DisplayPort stream configuration, link framing, video timing, MSA/VBID fields, secondary packet scheduling, audio N/M values, DSC, MSO, MST/MSE slot allocation, metadata packet line selection, double-buffer status, and ALPM sleep/standby transitions.
- HDMI packet generation, AVMUTE/general-control packets, ACR N/CTS values, audio packet timing, VBI packets, generic packet line selection, infoframes, metadata transmission, error/status bits, and DB update handshakes.
- AFMT audio data, infoframe contents, IEC 60958 channel-status fields, ISRC/UPC/EAN payload bytes, MPEG infoframes, generic packet payload bytes, audio CRC and ramp test controls, source selection, audio clock enable, FIFO overflow/status, and update/acknowledge bits.
- Digital encoder routing and enable state, lane enable state, source selection, stereosync, Dolby Vision enable/missed metadata status, CRC output, FIFO calibration/status, TMDS control characters, feedback, DC balancer, sync pattern, and forced-disable control.

Wrong constants would not be caught locally. They could cause consuming code to program the wrong bit, miss a status flag, acknowledge the wrong interrupt/status condition, corrupt HDMI/DP info packets, misconfigure audio clocks, or break DP link/DSC/MST/MSO behavior.

## Dependencies

This chunk depends on the rest of `dcn_2_1_0_sh_mask.h` for the include guard, surrounding generated context, and adjacent partial register definitions.

External dependencies are mostly generated-header and driver-contract dependencies:

- Register address macros for the same `DP2`, `DIG3`, `DP3`, and `DIG4` registers live in sibling ASIC register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- AMDGPU DCN display code consumes these constants through register-access helpers and generated register-field structures.
- The macro names mirror generated hardware register names. Consumers depend on exact spelling, instance numbering, and field naming.
- The repeated instance blocks rely on hardware-generation consistency. `DP2`/`DP3` and `DIG3`/`DIG4` are intentionally similar, but the authoritative source for correctness is the hardware register database or generator, not this chunk alone.

No local include, type, function, or build-system dependency is introduced in the requested range beyond the C preprocessor.

## Risks And Invariants

- The chunk is not self-contained. It starts after the `DP2_DP_SEC_FRAMING4` comment and several shift definitions, and ends before the rest of `DIG4_AFMT_60958_1`.
- The primary invariant is mask/shift alignment: every complete field should have a mask whose set bits match the shift and field width expected by hardware.
- Single-bit status and acknowledgement fields are high risk despite their small masks. Misaligned `_ACK`, `_CLR`, `_PENDING`, `_MISSED`, `_ERROR`, or `_STATUS` bits can lose or falsely clear hardware events.
- Multi-field packet byte registers use repeated 8-bit layouts. Mechanical mistakes in byte numbering, instance prefixes, or masks could corrupt HDMI/AFMT metadata packets without producing compile errors.
- `DP2_*` and `DP3_*`, as well as `DIG3_*` and `DIG4_*`, are largely mirrored. Copy/paste or regeneration drift between instances should be treated as suspicious unless the hardware spec confirms it.
- Several masks use full high-bit ranges such as `0x80000000L`, `0xFFFF0000L`, or `0xFF000000L`. Signedness assumptions in consuming code should rely on unsigned register helper behavior rather than plain signed arithmetic.
- Generated formatting and macro suffixes are part of the low-level contract. Renaming, reflowing values, or normalizing suffixes can break table-generation assumptions or make diffs harder to audit.

## Unresolved Cross-Chunk References

- Lines before 39598 contain the `//DP2_DP_SEC_FRAMING4` register comment plus `DP_SST_SDP_SPLITTING`, `DP_SEC_COLLISION_STATUS`, `DP_SEC_COLLISION_ACK`, and `DP_SEC_AUDIO_MUTE` shift definitions. This chunk only contains the last visible shift and all masks for that register.
- Lines after 42024 contain the remaining `DIG4_AFMT_60958_1` shift fields, including validity and right-channel channel-number fields, plus all masks for that register.
- The corresponding register address definitions are outside this `_sh_mask.h` range and must be matched in sibling generated DCN 2.1.0 register headers.
- The actual AMDGPU DCN call sites that program or read these fields are outside this chunk, so field usage patterns, ordering requirements, and required polling/acknowledgement sequences are not visible here.
- The generator and hardware register specification that justify these numeric masks and shifts are not present in the range; correctness cannot be independently derived from the macros alone.

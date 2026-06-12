# Chunk Research: chunk_f7626eb4b5b7_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 37478-39905

## Scope And Role

This chunk is part of AMD DCN 4.1.0's generated `*_sh_mask.h` register-field header. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, executable branches, storage definitions, or direct register accesses in this range.

The visible API is the macro namespace consumed by AMDGPU display register helpers. The chunk starts in the tail of `DIG3_TMDS_CTL2_3_GEN_CNTL`, covers `DIG3_DIG_VERSION`, audio formatter instances `AFMT0` through `AFMT3`, DME/VPG instances `0` through `3`, the DOUT I2C block, miscellaneous DIO status/power/clock/reset fields, DIG stream mapper controls for DIG0-DIG6, and the beginning of shared DCIO/UNIPHY routing. It ends after the first field shift of `UNIPHYB_CHANNEL_XBAR_CNTL`.

## APIs And Register Macro Surface

The chunk exposes the end of a DIG3 TMDS control register and a small DIG3 version surface:

- `DIG3_TMDS_CTL2_3_GEN_CNTL`: visible shifts and masks for TMDS control lanes 2 and 3 data select, delay, invert, modulation, feedback path, continuous feedback sync, and pattern output enable.
- `DIG3_DIG_VERSION`: `DIG_TYPE` shift and mask.

The AFMT blocks repeat the same audio formatter register families for `AFMT0`, `AFMT1`, `AFMT2`, and `AFMT3`:

- ACP and VBI packet setup: `AFMT*_AFMT_ACP` and `AFMT*_AFMT_VBI_PACKET_CONTROL` define ACP type/dependent bytes, ACP source, HDMI audio packets per line, and maximum packet send control.
- Audio packet and infoframe payloads: `AFMT*_AFMT_AUDIO_PACKET_CONTROL2`, `AFMT*_AFMT_AUDIO_INFO0`, and `AFMT*_AFMT_AUDIO_INFO1` define layout override/select, channel enables, DP audio stream ID, HBR/60958 overrides, checksum, channel count/type/extension, channel allocation, level shift, downmix inhibit, and LFE playback level.
- IEC 60958 channel status: `AFMT*_AFMT_60958_0`, `_1`, and `_2` define channel status flags, category/source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, valid L/R bits, and channel numbers 2-7.
- Test and CRC support: `AFMT*_AFMT_AUDIO_CRC_CONTROL`, `AFMT*_AFMT_AUDIO_CRC_RESULT`, and `AFMT*_AFMT_RAMP_CONTROL0` through `3` define CRC enable/source/channel/count/result, audio ramp min/max/inc/dec counts, sign, and test-channel disable bits.
- Runtime control/status: `AFMT*_AFMT_STATUS`, `AFMT*_AFMT_AUDIO_PACKET_CONTROL`, `AFMT*_AFMT_INFOFRAME_CONTROL0`, `AFMT*_AFMT_AUDIO_SRC_CONTROL`, and `AFMT*_AFMT_MEM_PWR` define audio enable/HBR/FIFO/change status, sample-send and acknowledgement controls, audio infoframe source/update, source selection, and formatter memory power force/disable/state/default low-power fields.

DME and VPG macros repeat for display instances `0` through `3`:

- `DME*_DME_CONTROL` and `DME*_DME_MEMORY_CONTROL`: metadata HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable, missed transmission status/clear, and DME memory power controls.
- `VPG*_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG*_VPG_GENERIC_PACKET_DATA`: generic packet data index and four data bytes.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL`: per-generic-packet frame update, immediate update, and pending bits for generic packet slots 0-14.
- `VPG*_VPG_GENERIC_STATUS` and `VPG*_VPG_MEM_PWR`: packet lock status, conflict occurred/clear, and VPG generic-stream-packet memory light sleep/power state.
- `VPG*_VPG_ISRC1_2_ACCESS_CTRL`, `VPG*_VPG_ISRC1_2_DATA`, `VPG*_VPG_MPEG_INFO0`, and `VPG*_VPG_MPEG_INFO1`: ISRC data indexing/data bytes and MPEG infoframe checksum/metadata/update fields.

The DOUT I2C block provides shared display I2C/DDC controller fields:

- `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, `DC_I2C_INTERRUPT_CONTROL`, and `DC_I2C_SW_STATUS`: transfer start/reset/DDC select/transaction count, SW/DMCU arbitration, abort controls, done interrupts/acks/masks for SW and DDC1-DDC6/DDCVGA, and SW transfer completion/error/NACK/request status.
- `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC6_HW_STATUS` plus `DC_I2C_DDCVGA_HW_STATUS`: per-DDC hardware status, done/request/urgent, and EDID detect status/valid-try/state fields.
- `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC6_SPEED` plus `DC_I2C_DDCVGA_SPEED`: threshold, filter-disable-during-stall, start/stop timing, and prescale fields.
- `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC6_SETUP` plus `DC_I2C_DDCVGA_SETUP`: data/clock drive, reset length, clock enable, EDID detect enable/mode, controller enable, intra-byte delay, intra-transaction delay, and time limit.
- `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` and `DC_I2C_DATA`: transaction read/write, stop-on-NACK, start/stop, byte count, data byte, data read/write, data index, and index write fields.
- `DC_I2C_EDID_DETECT_CTRL` and `DC_I2C_READ_REQUEST_INTERRUPT`: EDID detect wait/try/reset control plus per-DDC read-request occurred/int/ack/mask fields and global ack-enable/interrupt-type fields.

The miscellaneous DIO and DCIO surfaces include:

- `DIO_DCN_STATUS`, `DIO_SCRATCH0` through `DIO_SCRATCH7`, and `DIO_STATUS`: DCN active status, full-width scratch registers, and DIO enable state.
- `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`: ALPM wakeup status bits for DIGA through DIGG.
- `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, and `DIO_MEM_PWR_CTRL2`: I2C and DP link memory power state, light-sleep disable, and light-sleep force fields for DPA through DPG.
- `DIO_CLK_CNTL`, `DIO_POWER_MANAGEMENT_CNTL`, `DIO_STEREOSYNC_SEL`, `DIO_SOFT_RESET`, `DIO_HDMI_RXSTATUS_TIMER_CONTROL`, `DIO_PSP_INTERRUPT_STATUS`, and `DIO_PSP_INTERRUPT_CLEAR`: DIO test clock selection, display/ref/soc/sym/DP ref clock gate disables, HDCP clock gate disables, power-management reset/busy state, stereo sync routing, I2S/SPDIF soft resets, HDMI RX status timer fields, and PSP interrupt status/message/clear fields.
- `DIG0_STREAM_MAPPER_CONTROL` through `DIG6_STREAM_MAPPER_CONTROL`: stream-to-link target fields.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`: generic signal enable/select fields, DCIO test clock and gate disable, and genlock clock output selection.
- `UNIPHYA_LINK_CNTL`, `UNIPHYA_CHANNEL_XBAR_CNTL`, `UNIPHYB_LINK_CNTL`, and the first visible field of `UNIPHYB_CHANNEL_XBAR_CNTL`: channel inversion, channel crossbar source, and DOUT PHY channel enable fields for UNIPHY A, with UNIPHY B continuing beyond the chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers use these macros with matching register offsets and AMD display register helper macros to build register read/modify/write operations, field extraction, polling loops, interrupt handling, and hardware setup sequences.

The field names imply hardware workflows implemented elsewhere:

- AFMT users program HDMI/DP audio packets, audio infoframes, IEC 60958 channel status, CRC/test-ramp behavior, audio sample sending, FIFO overflow acknowledgement, and audio-enable-change acknowledgement.
- DME/VPG users select metadata requestors, enable metadata engines, coordinate double-buffered metadata updates, clear missed transmissions, write generic/ISRC/MPEG packet payload bytes, trigger frame or immediate updates, and monitor pending/conflict status.
- I2C/DDC users arbitrate ownership, program DDC speed/setup timing, enqueue up to four transactions, transfer data through indexed data registers, poll or service done/read-request interrupts, handle NACK/timeout/abort/overflow states, and use EDID detect controls.
- DIO/DCIO users inspect DCN activity, manage scratch state, respond to DP ALPM wakeups, gate clocks, control memory light sleep, reset audio subblocks, route streams to links, select stereo/genlock signals, and configure UNIPHY channel polarity/crossbar mapping.

Actual ordering requirements, locks, delays, polling conditions, access types, and error handling are not encoded in this header. They must come from the AMDGPU display implementation and the DCN 4.1.0 register specification.

## State And Invariants

The chunk defines state only as register bit positions and masks. Important visible state classes include:

- Audio formatter state: audio infoframe payloads, channel layout and enable fields, DP stream ID, HBR/60958 override bits, IEC 60958 channel status, audio CRC control/result, ramp generator settings, FIFO overflow, AZ audio/HBR enable, audio sample send/test/update controls, source selection, and AFMT memory power state.
- Metadata and video packet state: DME enable/requestor/stream/double-buffer/missed-transmission state and VPG generic packet data, update pending bits, packet conflict/lock status, ISRC data, MPEG info payload, and VPG memory power state.
- I2C/DDC state: controller start/reset and selected DDC line, arbitration ownership with SW and DMCU users, interrupt status/ack/masks, SW transfer errors, per-DDC hardware request/done/urgent status, EDID detect state, DDC bus timing/setup, transaction descriptors, data FIFO/index fields, and read-request interrupt state.
- DIO/DCIO state: DCN active flag, scratch registers, ALPM wakeup bits for DIGA-DIGG, I2C and DP memory power/light-sleep state, DIO and HDCP-related clock gating, power-management reset/busy bits, stereo sync selection, audio soft resets, HDMI RX status timer fields, PSP interrupt message/status, DIO enable, stream mapper targets, generic DC signal routing, genlock clock selection, and UNIPHY polarity/crossbar routing.

Repeated register families preserve a regular instance pattern: `AFMT0`-`AFMT3`, `DME0`-`DME3`, and `VPG0`-`VPG3` carry the same field layouts with only the instance prefix changed. The DDC setup/status/speed registers similarly repeat over DDC1-DDC6 and DDCVGA. Consumers should rely on the generated names and existing instance tables rather than infer physical connector order from the prefix alone.

## Dependencies

This fragment depends only on the C preprocessor and the surrounding include guard, but the constants are useful only with the rest of the DCN 4.1.0 register metadata.

Key external dependencies include:

- The matching DCN 4.1.0 offset/address header that defines register addresses for these shift/mask names.
- AMDGPU DC register helper macros and tables that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Display audio, HDMI/DP metadata, DME/VPG, DDC/I2C, stream-mapper, link-encoder, DCIO, and power-management implementation files that sequence these fields.
- Hardware register documentation or generator inputs for reset values, read/write permissions, write-one-to-clear behavior, field enumerations, and timing constraints.

## Risks And Edge Cases

- This generated-style data compiles even if a mask or shift is wrong. A single incorrect constant can update the wrong hardware bit, fail to acknowledge an interrupt/status bit, corrupt adjacent fields, or break display link/audio/DDC behavior.
- The range starts inside `DIG3_TMDS_CTL2_3_GEN_CNTL`; earlier shifts for lane 2 and lane 3 control fields are before line 37478, so this chunk alone is incomplete for that register.
- The range ends inside `UNIPHYB_CHANNEL_XBAR_CNTL`; only `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` is visible for that register, with the remaining shifts and all masks in the following chunk.
- Fields whose hardware name ends in `MASK` generate macro names like `..._MASK_MASK`, visible in I2C interrupt/read-request controls. String tooling must distinguish the field name from the generated mask suffix.
- Many names imply status, acknowledgement, clear, pending, or interrupt semantics, but the macro names do not encode whether a field is read-only, write-one-to-clear, self-clearing, double-buffered, or requires polling.
- Repeated AFMT/DME/VPG/DDC/DIG/UNIPHY instances create off-by-one and routing risks when mapping logical display instances to physical links, connectors, HPD/DDC lines, or PHY channels.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`; consumers should follow existing AMD helper conventions to avoid signedness-sensitive arithmetic or type promotion mistakes.
- I2C/DDC fields combine software, hardware, and DMCU arbitration/status in one generated surface. Correct use likely depends on ownership protocols and interrupt masking rules outside this header.

## Unresolved Cross-Chunk References

- Lines before 37478 contain the start of `DIG3_TMDS_CTL2_3_GEN_CNTL`, including field shifts not visible here.
- Lines after 39905 contain the rest of `UNIPHYB_CHANNEL_XBAR_CNTL`, then likely subsequent UNIPHY/DCIO fields needed to complete the DCIO routing surface.
- The empty address-block markers for `dcn_dcec_dio_dig3_hdcp2_hdcp2_dispdec`, `dcn_dcec_dio_hdcp_sha_dispdec`, `dcn_dcec_dio_hdcp1kp_dispdec`, and `dcn_dcec_dio_dio_dcperfmon_dc_perfmon_dispdec` expose no fields in this chunk; any relevant HDCP or perfmon definitions are outside this visible range or absent from this generated file section.
- Register offsets, reset values, enumerated field values, access permissions, and runtime sequencing are outside this `*_sh_mask.h` chunk and must be resolved from adjacent generated headers, register tables, and AMDGPU display code.
- Runtime consumers of these macros are not visible in the chunk. Behavior described here is inferred from generated register and field names plus AMD DC register-header conventions.

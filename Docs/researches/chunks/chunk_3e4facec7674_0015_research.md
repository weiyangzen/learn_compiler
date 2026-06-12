# Chunk Research: chunk_3e4facec7674_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 34988-37388

## Scope Notes

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, local variables, or runtime branches.

The requested line range starts inside the `DP1_DP_SEC_CNTL2` mask list, then covers the tail of the DP1 DisplayPort secondary-packet block, a full `DIG1` HDMI/TMDS digital block, a full `DP2` DisplayPort block, a full `DIG2` HDMI/TMDS digital block, and the beginning of the `DP3` DisplayPort block. It ends after the shift fields for `DP3_DP_DPHY_8B10B_CNTL`, before that register's masks. Within the range there are 2171 `#define` lines: 1086 `__SHIFT` macros and 1085 `_MASK` macros. The mismatch is caused by the chunk ending in the middle of `DP3_DP_DPHY_8B10B_CNTL`.

## APIs And Register Field Constants

The API surface exported by this chunk is the macro namespace for DCN 3.1.2 MMIO register fields. Consumers combine these field constants with register-offset macros from `dcn_3_1_2_offset.h` and AMD display register helper macros.

The generated convention is consistent across the slice:

- `REGISTER__FIELD__SHIFT` gives the bit offset for packing or decoding a field value.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field in the 32-bit register.

Major visible macro groups:

- `DP1` secondary-packet tail:
  - The first two lines are masks for `DP1_DP_SEC_CNTL2`, covering `DP_SEC_GSP7_SEND_ANY_LINE` and `DP_SEC_GSP11_PPS`; their register comment and matching shifts are before this range.
  - `DP1_DP_SEC_CNTL3` through `DP1_DP_SEC_CNTL6` define generic secondary packet line-number fields and per-GSP double-buffer disable bits.
  - `DP1_DP_SEC_CNTL7` defines send-active and send-in-idle status/control bits for GSP0 through GSP7.
  - `DP1_DP_DB_CNTL`, `DP1_DP_MSA_VBID_MISC`, `DP1_DP_SEC_METADATA_TRANSMISSION`, `DP1_DP_DSC_BYTES_PER_PIXEL`, `DP1_DP_ALPM_CNTL`, `DP1_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DP1_DP_GSP_EN_DB_STATUS` cover double-buffering, MSA/VBID overrides, metadata packets, DSC bytes-per-pixel, ALPM link sleep/standby, and GSP8-GSP11 packet status.
- `DIG1` digital/HDMI/TMDS block under `dce_dc_dio_dig1_dispdec`:
  - `DIG1_DIG_FE_CNTL` exposes front-end source selection, DP/HDMI mode enables, symbol clock controls, FE power gating, display BLANK and reset fields, and stream routing fields.
  - CRC/test-pattern groups include `DIG1_DIG_OUTPUT_CRC_CNTL`, `DIG1_DIG_OUTPUT_CRC_RESULT`, `DIG1_DIG_CLOCK_PATTERN`, `DIG1_DIG_TEST_PATTERN`, `DIG1_DIG_RANDOM_PATTERN_SEED`, and `DIG1_DIG_FIFO_STATUS`.
  - HDMI control groups include metadata packet control, HDMI mode/color/deep-color controls, status, audio/ACR/VBI packet controls, infoframe controls, generic packet controls 0-10, general-control packet fields, generic packet double-buffer status, and ACR value/status registers.
  - Backend/TMDS groups include `DIG1_AFMT_CNTL`, `DIG1_DIG_BE_CNTL`, `DIG1_DIG_BE_EN_CNTL`, `DIG1_TMDS_CNTL`, control characters, feedback, stereo sync selection, sync char patterns, control bits, DC balancer controls, TMDS generated-control registers, version, and force-disable bits.
- `DP2` DisplayPort block under `dce_dc_dio_dp2_dispdec`:
  - Link/stream setup is represented by `DP2_DP_LINK_CNTL`, pixel format, MSA colorimetry/misc/timing, lane config, stream enable/status, steering FIFO/TU overflow fields, video timing, video M/N, framing, HBR2 eye pattern, VBID/MSA location, and video interrupt controls.
  - PHY/training/test groups include DPHY internal control, DPHY control, training-pattern selection, symbol pattern registers, 8b/10b control, PRBS, scrambler, CRC enable/control/result, MST CRC control/status, fast training, bit-swap, and HBR2 pattern control.
  - Secondary data/audio groups include `DP2_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, secondary framing registers, audio N/M and readbacks, timestamp, packet count, metadata transmission, and generic secondary packet GSP8-GSP11 controls.
  - MST/MSO/DSC groups include MSE rate/update/SAT/link timing/status registers, MSE misc control, `DP2_DP_MSO_CNTL`, `DP2_DP_MSO_CNTL1`, `DP2_DP_DSC_CNTL`, and `DP2_DP_DSC_BYTES_PER_PIXEL`.
  - Link power and update-state groups include `DP2_DP_ALPM_CNTL`, `DP2_DP_DB_CNTL`, and `DP2_DP_GSP_EN_DB_STATUS`.
- `DIG2` digital/HDMI/TMDS block under `dce_dc_dio_dig2_dispdec`:
  - This is the instance-2 analog of the `DIG1` block in this same chunk, with the same field families under `DIG2_` prefixes.
  - It covers front-end selection and mode fields, CRC/test/FIFO state, HDMI audio/metadata/infoframe/generic-packet controls, HDMI GC/ACR fields, backend enable controls, TMDS control/sync/DC-balancer fields, version, and force-disable.
- `DP3` DisplayPort block beginning under `dce_dc_dio_dp3_dispdec`:
  - The visible portion covers link control, pixel format, MSA colorimetry/config/misc, stream control, steering FIFO/TU overflow, DPHY internal control, video timing and M/N values, framing, HBR2 eye pattern, VBID/MSA placement, video interrupt controls, DPHY control, training-pattern selection, symbol pattern registers, and `DP3_DP_DPHY_8B10B_CNTL` shifts.
  - The masks for `DP3_DP_DPHY_8B10B_CNTL` and later DP3 PHY/secondary/MST/MSO/DSC fields are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants during preprocessing and compilation.

The implied external control flow is:

1. Select a register-offset macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, such as `regDP1_DP_SEC_CNTL2`, `regDIG1_DIG_FE_CNTL`, `regDP2_DP_LINK_CNTL`, `regDIG2_DIG_FE_CNTL`, `regDP3_DP_LINK_CNTL`, or `regDP3_DP_DPHY_8B10B_CNTL`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the 32-bit MMIO register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode field payloads.
4. Rely on higher-level driver sequencing for HDMI packet setup, TMDS enablement, DisplayPort stream setup, link training, secondary data packet scheduling, audio/metadata transport, MST/MSO/DSC setup, ALPM transitions, and double-buffer commits.

The constants do not encode legal enum values, reset values, access type, write-one-to-clear behavior, ordering requirements, lock/unlock protocol, polling timeouts, or hardware errata.

## State And Data Model

This chunk creates no software storage. It describes hardware register state and bit layouts.

Important visible state shapes:

- DisplayPort secondary packet state is split across packet enable, send, send-pending, send-active, deadline-missed, line-reference, line-number, send-in-idle, PPS, and double-buffer disable/status fields.
- DisplayPort stream state includes link-training completion/status, embedded-panel mode, pixel encoding/depth/combine, lane configuration, stream enable/status/deferred disable, MSA/VBID metadata, video timing, video M/N values, framing, FIFO/TU overflow, and stream-disable interrupts.
- DisplayPort PHY/training state includes FEC enable/ready/active status, scrambler selection/disable/advance/count/K-code, DPHY bypass/skew bypass, training pattern selection, symbol pattern values, 8b/10b reset/disparity fields, PRBS seed/selection, CRC result/status, MST CRC controls, and fast-training fields.
- MST/MSO/DSC state for DP2 includes MSE stream allocation table entries/status, rate control/update state, MSO stream slice controls, DSC enable/mode/slice fields, DSC bytes-per-pixel, and metadata packet transmission.
- HDMI/DIG state includes frontend source selection, DP/HDMI path enables, symbol clock source, front-end power gating, stream routing, CRC/test-pattern/FIFO state, HDMI mode and deep-color settings, audio/ACR/VBI/infoframe/generic packet control, generic packet line numbers and double-buffer pending state, AVMUTE/GC fields, and ACR readback.
- TMDS state includes backend enable, lane enable, TMDS enable, control characters, feedback path, stereo sync selection, sync character patterns, control-bit generation, data delay/invert/modulation, DC balancing, generated control outputs, version, and force-disable.

Because masks are already shifted into position, callers should clear/isolate with `*_MASK` and pack payloads by shifting values by `__SHIFT`. Treating a mask as an unshifted width mask, or shifting it again, targets the wrong bits.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_1_2_sh_mask.h` for the file-level license, include guard, earlier generated definitions, and later generated definitions split away by the requested range.

The direct address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`. Representative paired offsets visible there include:

- `regDP1_DP_SEC_CNTL2` at `0x2253`, base index `2`.
- `regDIG1_DIG_FE_CNTL` at `0x218b`, base index `2`.
- `regDP2_DP_LINK_CNTL` at `0x2308`, base index `2`.
- `regDIG2_DIG_FE_CNTL` at `0x228b`, base index `2`.
- `regDP3_DP_LINK_CNTL` at `0x2408`, base index `2`.
- `regDP3_DP_DPHY_8B10B_CNTL` at `0x241c`, base index `2`.

Repository include sites for this generated DCN 3.1.2 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`

Operational semantics are supplied by AMD display driver code and hardware register documentation, not by this header. Expected users are stream-encoder, link-encoder, IRQ, DMUB, resource, link-training, audio/packet, MST/MSO/DSC, and display power-management paths that compose generated offset and mask tables with register helper macros.

## Risks And Edge Cases

- The chunk is not self-contained at either boundary. It starts with two `DP1_DP_SEC_CNTL2` masks whose comment, shifts, and earlier masks are before line 34988, and it ends with three `DP3_DP_DPHY_8B10B_CNTL` shifts whose masks are after line 37388.
- `*_MASK` constants are positioned masks. Double-shifting them or using them as unpositioned width masks can silently corrupt unrelated fields.
- Many fields are status, pending, ACK, interrupt, deadline-missed, reset, lock, or hardware handshake bits. Blind read-modify-write sequences can clear, trigger, or miss hardware events depending on the unshown access semantics.
- HDMI generic packet controls are spread across many registers: send/continuous send, line reference, line number, update lock disable, immediate send, pending status, and double-buffer state. Programming only one family of fields can leave packet transmission inconsistent.
- DP secondary packet, audio, metadata, PPS, DSC, and ALPM fields interact with stream timing and double-buffer update state that this header does not describe.
- DP2 and DP3 field families are nearly identical by prefix. Instance mixups compile cleanly but program the wrong DisplayPort link.
- DIG1 and DIG2 HDMI/TMDS families are also repeated by prefix. Using the wrong instance can affect the wrong encoder path, connector, packet stream, or backend.
- Link training, FEC, scrambler, 8b/10b, PRBS, CRC, MST CRC, fast-training, MST/MSO, and DSC fields are dense and timing-sensitive. A mask typo or stale generated value can cause link bring-up, stream allocation, audio, metadata, or compression failures.
- Constants use C long literals with an `L` suffix even though the register fields are 32-bit. Consumers should keep using the established AMD register-helper width model instead of inferring host `long` semantics.
- This file appears generated from hardware metadata. Manual edits or cross-family deduplication are high risk unless checked against the authoritative generated source for DCN 3.1.2.

## Unresolved Cross-Chunk References

- The complete `DP1_DP_SEC_CNTL2` group begins before line 34988. This chunk only includes `DP_SEC_GSP7_SEND_ANY_LINE_MASK` and `DP_SEC_GSP11_PPS_MASK`.
- Earlier DP1 groups before `DP1_DP_SEC_CNTL2` are outside this chunk and are needed for the full DP1 link, stream, PHY, secondary, MST/MSO, and DSC context.
- The rest of `DP3_DP_DPHY_8B10B_CNTL` is after line 37388, including masks for the three shifts visible here.
- Later DP3 DPHY PRBS/scrambler/CRC, fast-training, secondary packet, MSE/MSO/DSC, ALPM, GSP, and double-buffer status groups are outside this chunk.
- Register offsets and base indices are not defined in this shift/mask header; they live in `dcn_3_1_2_offset.h`.
- The file's include guard, license, and surrounding generated DCN 3.1.2 register definitions are outside the requested slice.
- Actual behavioral sequencing lives in AMDGPU/DC consumers of these macros, including DMUB DCN 3.1 code, DCN 3.1 resource construction, IRQ service setup, stream encoder setup, DisplayPort link training, HDMI/DP packet programming, audio/metadata transport, and MST/MSO/DSC programming paths.

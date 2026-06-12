# Chunk Research: chunk_420d9b8aba8e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 39611-42004

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, inline helpers, branches, loops, or direct register accesses in this range. The effective API is the set of `#define` names that encode register field positions and masks for DCN display I/O blocks.

The dominant naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` for a bitfield's low bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask, generally a 32-bit hexadecimal literal with `L` suffix.

Consumers are expected to combine these constants with matching register-address definitions from adjacent ASIC register headers and with DRM/AMDGPU register access helpers elsewhere in the tree.

## Exported API Surface

The chunk covers these macro families:

- `DP0_*`: the tail of the DisplayPort 0 register-mask block, beginning inside `DP0_DP_SEC_PACKET_CNTL` and continuing through MSE/MST, MSA timing, MSO, DSC, secondary packet, double-buffer, metadata, ALPM, and GSP8-GSP11 fields.
- `VPG1_*`: Video Packet Generator 1 generic packet, frame update, immediate update, status, memory power, ISRC, and MPEG info field definitions.
- `AFMT1_*`: Audio Formatter 1 VBI/audio packet, channel status, CRC, ramp, status, infoframe, source, and memory power field definitions.
- `DME1_*`: Display Micro-Engine 1 control and memory-control field definitions.
- `DIG1_*`: Digital encoder 1 frontend/backend, HDMI, TMDS, CRC, test-pattern, FIFO, metadata, generic packet, ACR, and lane/disable field definitions.
- `DP1_*`: DisplayPort 1 link, pixel format, stream, physical layer, secondary packet, MSE/MST, MSA timing, MSO, DSC, metadata, ALPM, and GSP field definitions.
- `VPG2_*`: start of Video Packet Generator 2 generic packet/update/status/memory-power/ISRC field definitions; the block continues beyond this chunk.

## Register Blocks and State Modeled

### DP0 continuation

Lines 39611-40070 finish a DP0 DisplayPort block. The first visible lines are only the last three masks for `DP0_DP_SEC_PACKET_CNTL`, so the corresponding shift definitions and earlier masks are outside this chunk.

The DP0 state represented here includes:

- Multi-stream transport allocation/rate state via `DP0_DP_MSE_RATE_CNTL`, `DP0_DP_MSE_RATE_UPDATE`, `DP0_DP_MSE_SAT0` through `SAT2`, `DP0_DP_MSE_SAT_UPDATE`, and corresponding `*_STATUS` registers.
- Main Stream Attribute timing fields via `DP0_DP_MSA_TIMING_PARAM1` through `PARAM4`, including totals, starts, sync widths, polarities, height, and width.
- Multi-stream output enable maps via `DP0_DP_MSO_CNTL` and `DP0_DP_MSO_CNTL1`, covering SST link count and secondary packet stream enables for stream, ASP, ATP, AIP, ACM, GSP0-GSP7, MPG, and ISRC.
- DSC mode, slice width, and bytes-per-pixel fields via `DP0_DP_DSC_CNTL` and `DP0_DP_DSC_BYTES_PER_PIXEL`.
- Secondary packet scheduling and status fields via `DP0_DP_SEC_CNTL2` through `CNTL7`, `DP0_DP_SEC_METADATA_TRANSMISSION`, and `DP0_DP_GSP8_CNTL` through `GSP11_CNTL`.
- Double-buffer state via `DP0_DP_DB_CNTL`, including pending/taken/clear/lock/disable and vupdate double-buffer bits.
- ALPM/link-training state via `DP0_DP_ALPM_CNTL`, including ML PHY sleep/standby send and pending fields.
- GSP enable double-buffer status via `DP0_DP_GSP_EN_DB_STATUS`.

### VPG1

Lines 40072-40252 define the `dce_dc_dio_dig1_vpg_vpg_dispdec` address block. It describes packet generator state for DIG1:

- Indexed generic packet data access through `VPG1_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG1_VPG_GENERIC_PACKET_DATA`.
- Frame-based and immediate update controls for generic packet slots 0-14, each with request bits and pending bits.
- Lock/conflict state through `VPG1_VPG_GENERIC_STATUS`.
- GSP memory light-sleep/power state through `VPG1_VPG_MEM_PWR`.
- ISRC indexed data bytes through `VPG1_VPG_ISRC1_2_ACCESS_CTRL` and `VPG1_VPG_ISRC1_2_DATA`.
- MPEG packet bytes through `VPG1_VPG_MPEG_INFO0` and `VPG1_VPG_MPEG_INFO1`.

### AFMT1

Lines 40253-40414 define the `dce_dc_dio_dig1_afmt_afmt_dispdec` audio formatter block. The fields model HDMI/DP audio sideband state:

- VBI and audio packet control through `AFMT1_AFMT_VBI_PACKET_CONTROL`, `AFMT1_AFMT_AUDIO_PACKET_CONTROL`, and `AFMT1_AFMT_AUDIO_PACKET_CONTROL2`.
- Audio infoframe payload fields in `AFMT1_AFMT_AUDIO_INFO0` and `AFMT1_AFMT_AUDIO_INFO1`.
- IEC 60958 channel status and validity fields in `AFMT1_AFMT_60958_0`, `AFMT1_AFMT_60958_1`, and `AFMT1_AFMT_60958_2`.
- CRC generation/control/result state through `AFMT1_AFMT_AUDIO_CRC_CONTROL` and `AFMT1_AFMT_AUDIO_CRC_RESULT`.
- Test ramp controls through `AFMT1_AFMT_RAMP_CONTROL0` through `RAMP_CONTROL3`.
- Audio formatter status, infoframe scheduling, audio source selection, and memory power control through `AFMT1_AFMT_STATUS`, `AFMT1_AFMT_INFOFRAME_CONTROL0`, `AFMT1_AFMT_AUDIO_SRC_CONTROL`, and `AFMT1_AFMT_MEM_PWR`.

### DME1

Lines 40415-40441 define the `dce_dc_dio_dig1_dme_dme_dispdec` block. This is a small field surface for DME control:

- `DME1_DME_CONTROL` exposes enable, source select, target select, software reset, and status fields.
- `DME1_DME_MEMORY_CONTROL` exposes light-sleep disable, force, and memory power state fields.

### DIG1

Lines 40442-41063 define the main `dce_dc_dio_dig1_dispdec` block. This chunk's `DIG1_*` constants cover:

- Frontend/backend encoder control with `DIG1_DIG_FE_CNTL`, `DIG1_DIG_BE_CNTL`, and `DIG1_DIG_BE_EN_CNTL`.
- Output CRC control/result, clock pattern, test pattern, random-pattern seed, and FIFO status fields.
- HDMI metadata, core control/status, audio packet, ACR packet, VBI, infoframe, generic packet, GCP, DB, and ACR numeric/status fields.
- Generic HDMI packet controls 0, 5, 6, and 7-10, including packet send, line number, continuation, and double-buffer fields.
- AFMT gating through `DIG1_AFMT_CNTL`.
- TMDS controls, control characters, feedback, stereo sync selection, sync character patterns, CTL bits, DC balancer, and CTL generator controls.
- Version, lane enable, and forced disable state through `DIG1_DIG_VERSION`, `DIG1_DIG_LANE_ENABLE`, and `DIG1_FORCE_DIG_DISABLE`.

### DP1

Lines 41064-41843 define most of the `dce_dc_dio_dp1_dispdec` block. The DP1 field families mirror the earlier DP0 block but include the full start of the port in this chunk:

- Link control, pixel format, MSA colorimetry/config/misc, video stream control, steer FIFO, timing, N/M values, framing, and VBID fields.
- DPHY control, training-pattern selection, symbol controls, 8b/10b, PRBS, scrambler, CRC enable/control/result, MST CRC state, and fast training state.
- Secondary packet control through `DP1_DP_SEC_CNTL`, `DP1_DP_SEC_CNTL1`, framing registers, audio N/M and readback registers, timestamp, and packet control.
- MSE/MST rate, slot allocation table, update, link timing, misc, and status registers.
- MSA timing parameter fields, MSO secondary-packet enable fields, DSC mode/slice width/bytes-per-pixel fields.
- GSP1-GSP7 scheduling in `DP1_DP_SEC_CNTL2` through `CNTL7`, GSP8-GSP11 controls, metadata transmission, double-buffer control, MSA/VBID override, ALPM, and GSP enable double-buffer pending status.

### VPG2 beginning

Lines 41844-42004 start the `dce_dc_dio_dig2_vpg_vpg_dispdec` block. Visible fields cover:

- Generic packet indexed data access and four-byte data lanes.
- Frame update and immediate update controls for generic packet slots 0-14, including pending bits.
- Generic lock/conflict/clear status.
- GSP memory light-sleep and power state.
- ISRC1/2 access index and the four visible ISRC data byte fields.

The VPG2 block is incomplete at the end of this chunk.

## Control Flow

There is no runtime control flow in this chunk. Ordering still matters for generated-header consumers and for human navigation:

1. The file lists mask/shift constants in hardware-register order.
2. Address-block comments split logical display hardware instances.
3. Repeated channel instances use consistent prefixes (`DP0` then `VPG1`/`AFMT1`/`DME1`/`DIG1`, then `DP1`, then `VPG2`).

Any behavioral control flow is in consuming driver code that writes or reads these fields through register helper macros; this chunk only supplies bit positions and masks.

## Dependencies

This chunk depends on the broader generated ASIC register contract:

- Matching register address definitions must exist outside this `_sh_mask.h` file, typically in paired offset/header files for DCN 3.0.0.
- Consumers rely on Linux DRM/AMDGPU/DC register access macros to apply these masks and shifts.
- The constants implicitly depend on DCN 3.0.0 hardware documentation or the generator source that produced the header.
- Because many blocks are duplicated by hardware instance, semantic correctness depends on the prefix matching the correct instance address block (`DP0` versus `DP1`, `DIG1` versus later DIG blocks, `VPG1` versus `VPG2`).

No local include directives, typedefs, functions, or external symbols are introduced in this line range.

## Risks and Maintenance Notes

- Generated-file risk: manual edits are high risk because a single wrong mask or shift can silently corrupt display hardware programming. Changes should come from the register generator or authoritative hardware tables.
- Boundary risk: this chunk starts mid-register (`DP0_DP_SEC_PACKET_CNTL`) and ends mid-address-block (`VPG2_*`), so standalone review cannot fully validate those surrounding register groups.
- Repetition risk: DP0/DP1 and VPG1/VPG2 fields are structurally similar. Copy/paste or generator-template errors can leave one instance with a mismatched field width or shift while the other appears correct.
- Width risk: wide masks such as `0xFFFF0000L`, `0xF0000000L`, and `0x80000000L` rely on consumers using unsigned or appropriately widened arithmetic when composing values.
- Hardware-state risk: many fields are command/status pairs, especially `*_SEND`, `*_PENDING`, `*_ACTIVE`, `*_DEADLINE_MISSED`, `*_DB_*`, and `*_UPDATE_PENDING`. Incorrect polling or clearing behavior in consuming code would not be visible from this header alone.
- Naming risk: misspelled hardware names are part of the ABI of generated headers. For example `CONFLICT_OCCURED` appears in VPG status fields and should not be "corrected" locally unless all generated consumers change with it.

## Unresolved Cross-Chunk References

- Lines before 39611 likely contain the start of `DP0_DP_SEC_PACKET_CNTL`, including the shift definitions for the visible `DP_SEC_ASP_PRIORITY`, `DP_SEC_VERSION`, and `DP_SEC_ASP_CHANNEL_COUNT_OVERRIDE` masks.
- Earlier chunks likely define the beginning of the `DP0` display-port block and possibly address blocks for DIG0/VPG0/AFMT0/DME0.
- Later chunks are needed to finish the `VPG2` block after `VPG2_VPG_ISRC1_2_DATA`; based on the VPG1 pattern visible in this chunk, subsequent VPG2 MPEG info fields are likely nearby but are outside the requested range.
- Register address definitions, reset values, access permissions, and semantic enumerations are not visible in this `_sh_mask.h` chunk.
- Runtime users that program these fields are not visible here, so this report cannot confirm which fields are actively used by the AMDGPU DCN code paths.

# Chunk Research: chunk_ac39fea78ea4_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 28784-31001

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It contains 2,218 preprocessor definitions and no functions, structs, enums, includes, storage, or executable C statements. The visible API surface is entirely `#define` constants following the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The chunk starts in the mask half of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, completes the tail of the `DIG1` HDMI/TMDS register block, covers a large `DP1` DisplayPort block, covers `VPG2`, `AFMT2`, `DME2`, and most of the `DIG2` digital/HDMI/TMDS block, then enters the beginning of `DP2` and stops inside `DP2_DP_MSO_CNTL`.

## APIs And Data Defined

The exported constants are compile-time bitfield metadata for DCN 3.5.1 display hardware registers. There are 1,105 visible `__SHIFT` macros and 1,113 visible `_MASK` macros. The mask count is higher because the first visible lines are masks for a register whose matching shifts begin before this chunk.

Major visible groups:

- `DIG1_*`: the chunk starts with generic HDMI packet double-buffer pending masks for packets 1-14, then defines HDMI double-buffer control, HDMI ACR CTS/N fields and status for 32/44/48 kHz families, AFMT audio clock state, digital backend routing and HPD selection, TMDS sync/control-character fields, TMDS feedback, sync pattern, control bits, DC balancer, sync DC-balance characters, generated control fields for TMDS control signals 0-3, and the `DIG_VERSION` field.
- `DP1_*`: a complete large DisplayPort instance block covering link status/training completion, pixel format, MSA colorimetry/configuration/misc/timing, video stream control, steer FIFO, video timing and M/N, link framing, HBR2 eye pattern, VBID/MSA placement, video-disable interrupt controls, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC/MST-CRC/fast-training controls and status, secondary data packet controls and framing, audio N/M and readback fields, timestamp mode, secondary packet control, MST MSE rate/update/SAT tables/status, DPIA spare bits, MSO and DSC controls, secondary control extension registers, double-buffer control, MSA/VBID misc, metadata transmission, ALPM controls, GSP8-GSP11 controls, GSP enable double-buffer status, and AUX-less ALPM control registers.
- `VPG2_*`: generic packet access/data fields, frame-update and immediate-update controls for generic stream packets 0-14, generic packet status, memory power state, ISRC access/data, and MPEG info packet payload fields.
- `AFMT2_*`: audio formatter fields for VBI packet control, audio packet control/timing/layout/channel metadata, audio infoframe bytes, IEC 60958 channel status fields, audio CRC control/result/status, ramp generator controls, infoframe source/update, audio source select, and AFMT memory power state.
- `DME2_*`: dynamic metadata engine enable/requestor/stream type, metadata double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power controls.
- `DIG2_*`: second digital encoder instance fields for front-end source/stereosync/bypass selection, output CRC, clock/test/random patterns, FIFO control/calibration/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI general control and double-buffer control, ACR values/status, AFMT clock state, backend routing/HPD selection, TMDS sync/control-character/feedback/stereosync/sync-pattern/control-bit/DC-balance/generated-control fields, and `DIG_VERSION`.
- `DP2_*`: the start of the second DisplayPort instance, from link control through video/MSA/DPHY/secondary-packet/MSE/MSA-timing fields and the first ten definitions of `DP2_DP_MSO_CNTL`.

## Control Flow

There is no local control flow. The preprocessor makes the constants available to C translation units that include `dcn_3_5_1_sh_mask.h`.

The runtime control flow is external and follows the AMD display register-helper pattern: DCN 3.5.1 code includes the matching offset and shift/mask headers, selects a symbolic register, uses the corresponding `__SHIFT` and `_MASK` macros to compose or extract bitfields, and performs MMIO reads, writes, or read-modify-write operations through display register access helpers. Hardware then acts on fields such as `*_ENABLE`, `*_SEND`, `*_PENDING`, `*_ACK`, `*_CLR`, `*_LOCK`, `*_DISABLE`, `*_INT`, and `*_MASK`.

## State Model

This chunk does not allocate or mutate software state. It names bit positions for hardware register state. The represented state includes:

- HDMI packet scheduling, generic packet double-buffer pending state, ACR N/CTS programming and readback, HDMI error/AVMUTE/scrambling/deep-color controls, VBI and infoframe packet controls, and HDMI metadata packet state.
- Digital encoder routing, frontend/backend source selection, HPD selection, FIFO enable/reset/calibration/error status, output CRC/test/random pattern controls, and TMDS encoding/control/test/DC-balance state.
- DisplayPort link, video stream, MSA timing, DPHY training/scrambling/CRC/fast-training, secondary packet, audio packet, MST MSE rate/SAT allocation, MSO, DSC, metadata, GSP, ALPM, and AUX-less ALPM state for the `DP1` instance and the beginning of `DP2`.
- VPG, AFMT, and DME instance-2 packet/audio/metadata/power-management state.

Most fields have paired shift and mask macros in this chunk. Some pairs are split across chunk boundaries, so merged research must preserve the surrounding context before treating individual registers as complete.

## Dependencies

The constants depend on the generated DCN 3.5.1 register-layout contract. The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; that file supplies register offsets while this file supplies field shifts and masks.

Direct include consumers visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`

The macros also depend on AMD display register helper conventions that token-paste register and field names into generated identifiers. No helper functions or include guards are visible in this chunk; those live outside the requested line range.

## Risks And Invariants

Generated-map fidelity is the central invariant. A wrong bit position or mask can still compile but program the wrong hardware field, causing HDMI packet timing issues, audio ACR errors, bad infoframes, broken TMDS output, FIFO errors, failed DisplayPort link training, missed or spurious interrupts, incorrect MST slot allocation, ALPM sequencing failures, or metadata/GSP packet loss.

Several visible fields are status, pending, interrupt, acknowledge, clear, lock, or disable fields. This header does not encode access permissions, reset values, read-only behavior, or write-one-to-clear semantics. Consumers must preserve those semantics from hardware documentation and driver conventions.

The repeated instance layout is a copy/paste hazard. `DIG1`/`DIG2`, `DP1`/`DP2`, `VPG2`, `AFMT2`, and `DME2` prefixes are part of the API. Mixing a field from one instance with an offset or register table entry from another can silently target the wrong display block.

The `L` suffix on masks gives C long integer constants. These are intended for 32-bit register fields, but consumers should rely on the established register helpers rather than assumptions about host `long` width or signedness.

Field names that themselves contain `MASK` produce generated macro names such as `HDMI_ERROR_MASK_MASK` or `DP_VID_STREAM_DISABLE_MASK_MASK`. These are expected naming artifacts, not duplicate suffix mistakes.

## Unresolved Cross-Chunk References

The first visible line is not the beginning of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`. Earlier lines define `HDMI_GENERIC14_LINE`, `HDMI_GENERIC0_EN_DB_PENDING`, and the shift macros for the pending fields whose masks appear at lines 28784-28797.

The final visible line stops inside `DP2_DP_MSO_CNTL`. The remaining `DP2_DP_MSO_CNTL` masks and later `DP2_DP_MSO_CNTL1`, DSC, secondary-control extension, DB, metadata, ALPM, GSP, and AUX-less ALPM fields continue after line 31001.

Absolute register offsets, register-list aggregation, legal field values, reset defaults, per-field access direction, and the policy deciding when each field is programmed are outside this chunk. They must be resolved from `dcn_3_5_1_offset.h`, DCN 3.5.1 consumer code, hardware documentation, or the final merged per-file report.

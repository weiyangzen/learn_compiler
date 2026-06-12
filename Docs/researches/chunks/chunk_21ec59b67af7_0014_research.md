# Chunk Research: chunk_21ec59b67af7_0014

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 28796-31013

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It contains 2,218 preprocessor exports and no C functions, structs, enums, storage definitions, includes, or executable statements. The API surface is entirely `#define` constants using the naming pattern `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.

The constants describe bit positions and masks for display engine register fields in the `DIG1`, `DP1`, `VPG2`, `AFMT2`, `DME2`, `DIG2`, and beginning `DP2` blocks. Runtime code uses these macros indirectly through AMD display register access helpers to compose, update, and decode memory-mapped hardware register values.

## API Surface

The chunk begins in the middle of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, covering the high `HDMI_GENERIC*_EN_DB_PENDING` fields and the `HDMI_GENERIC14_LINE` mask. It then completes the `DIG1` HDMI/TMDS tail: double-buffer status/control, HDMI ACR CTS/N fields for 32/44/48 kHz families, ACR status, audio format clock control, backend source/HPD selection, TMDS sync/control characters, DC balancer fields, and TMDS generated-control fields for lanes/control bits 0-3.

The `DP1` section is the largest complete block in this span. It exports masks and shifts for DisplayPort link status, pixel format, MSA colorimetry/configuration/misc/timing, video stream control, steer FIFO, video M/N timing, link framing, HBR2 test pattern, VBID/MSA placement, video-disable interrupt state, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC/Fast Training fields, secondary data packet control/framing/audio timestamp/audio M/N packet fields, MST MSE rate and slot allocation tables/status, DPIA spare bits, MSO control, DSC control, expanded secondary packet controls, double-buffer control, metadata transmission, ALPM and AUX-less ALPM controls, and GSP8-GSP11 controls/status.

The `VPG2` section provides generic packet data access, four byte-wide generic packet data fields, generic stream packet frame-update and immediate-update controls with pending bits for generic packets 0-14, generic status, memory power control, ISRC access/data, and MPEG info packet payload fields.

The `AFMT2` section exports audio formatter masks for VBI packet control, audio packet timing/layout/channel control, audio infoframe bytes, IEC 60958 channel-status fields, audio CRC control/result/status, ramp generator control, infoframe control, audio source select, and memory power state.

The `DME2` section defines dynamic metadata engine controls, including metadata enable, line reference, HDMI metadata line, and memory power controls.

The `DIG2` section mirrors much of the earlier `DIG1` digital/HDMI/TMDS surface for the second digital engine: frontend enable/reset/source selection, output CRC, clock/test/random patterns, FIFO control and calibration state, HDMI metadata/control/status/audio/ACR/VBI/infoframe controls, generic packet controls 0-10, HDMI general control, HDMI double-buffer control, ACR values/status, AFMT clock control, backend routing, and TMDS controls.

The chunk then starts the `DP2` block and reaches the first field of `DP2_DP_MSO_CNTL`. Visible `DP2` exports cover link/pixel/MSA/video/DPHY/CRC/fast-training/secondary-packet/MST-MSE timing and allocation fields analogous to the earlier `DP1` register set.

## Control Flow

There is no direct control flow in this chunk. The only operational effect occurs at compile time when the C preprocessor makes the constants available to code that includes `dcn_3_5_0_sh_mask.h`.

Consumer control flow is external: driver code chooses a register, combines a field value with the corresponding `__SHIFT` and `_MASK`, writes it through register helper macros, or reads a register and decodes fields using these constants. Hardware state machines then act on fields such as `*_SEND`, `*_PENDING`, `*_ACK`, `*_LOCK`, `*_ENABLE`, interrupt mask/clear bits, ALPM sequencing bits, DPHY training fields, and MST slot-allocation update bits.

## State Model

This chunk defines symbolic access to hardware register state; it does not allocate software state. The state represented by these constants includes:

- HDMI generic packet line scheduling, immediate sends, double-buffer pending state, ACR N/CTS values, error status, AVMUTE/general-control state, infoframe and VBI packet control, deep color and scrambling settings.
- Digital backend/frontend routing state, FIFO calibration/reset/error state, test pattern/CRC/readback state, and TMDS encoding/test/DC-balance state.
- DisplayPort link training, pixel/MSA/video timing, DPHY training/scrambling/CRC/FEC/fast-training status, secondary packet transmission, MST MSE rate/SAT allocation, MSO, metadata, and ALPM/AUX-less ALPM state.
- VPG and AFMT packet/audio state for the second instance, including packet payload bytes, frame/immediate update pending flags, audio channel metadata, CRC, and power state.

Most definitions are paired shift/mask constants. Correct use requires matching the shift and mask for the same register field; mixing instances, such as `DIG1` with `DIG2` or `DP1` with `DP2`, can silently write the wrong hardware block.

## Dependencies

The macros depend on the generated register naming and layout contract for AMD DCN 3.5.0 ASIC headers. The companion offset header, `dcn_3_5_0_offset.h`, supplies register addresses; this file supplies bitfield positions and masks. Known include consumers visible in the repository include DMUB DCN 3.5 code paths that include both `dcn/dcn_3_5_0_offset.h` and `dcn/dcn_3_5_0_sh_mask.h`, for example `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`.

No local include guards or helper macros are visible in this chunk; they are outside the requested line range. The constants also depend on external register access helpers in AMD display code, but those helpers are not defined in this span.

## Risks

The main risk is register-definition drift. These generated constants must match the hardware specification and companion offset header exactly; a wrong bit shift or mask can cause bad display programming, missed interrupts, stuck pending bits, broken audio/video packet timing, link-training failures, incorrect MST slot allocation, or power-state sequencing issues.

Several fields are status, pending, ack, clear, or mask bits. Driver writers must preserve write-one-to-clear and read-only semantics from the hardware spec; this header does not encode access permissions. The `L`-suffixed hex constants are intended as 32-bit register masks, but their C type may be `long`, so consumers should avoid assumptions that depend on signedness or width beyond normal register-helper usage.

The repeated instance structure increases copy/paste risk. `DIG1` and `DIG2`, and `DP1` and `DP2`, expose nearly identical field names with different prefixes. Automated generation reduces risk, but manual references in driver code can still accidentally target the wrong instance.

## Unresolved Cross-Chunk References

The first visible line is not the start of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`. Earlier lines in the previous chunk define `HDMI_GENERIC14_LINE__SHIFT` and `HDMI_GENERIC0` through `HDMI_GENERIC7` pending shifts for the same register. This report treats `DIG1_HDMI_GENERIC_PACKET_CONTROL10` as partial.

The final visible line is only `DP2_DP_MSO_CNTL__DP_MSO_NUM_OF_SSTLINK__SHIFT`. The remaining `DP2_DP_MSO_CNTL` shifts/masks and following `DP2_DP_MSO_CNTL1` fields continue after line 31013 in the next chunk.

The file-level include guard, generation metadata if any, full macro namespace, and later instances beyond the start of `DP2_DP_MSO_CNTL` are outside this chunk. The exact runtime call sites for every individual field are also outside this chunk and should be resolved from the merged per-file report or consumer-source research.

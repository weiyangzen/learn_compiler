# Chunk Research: chunk_fe1006df0996_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 30158-32555

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range starts in the middle of `DP1_DP_GSP8_CNTL`, covers the end of the visible DP1 secondary packet/auxless ALPM fields, then includes full `DIG1`, full `DP2`, full `DIG2`, and the beginning of `DP3` through part of `DP3_DP_DPHY_CNTL`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields whose hardware name already includes `MASK` produce names such as `*_MASK_MASK`.
- `DP1_*` tail macros cover generic secondary packet controls `GSP8` through `GSP11`, GSP enable double-buffer pending status for packet slots 0-11, and auxless ALPM controls. Visible ALPM fields include PHY sleep repeat/delay/interval, hold time, wakeup send/pending/immediate, LFPS cycle parameters, FEC enable timing, silence period, wakeup/FEC line numbers, hardware mode controls, frame number, and wakeup interrupt status/clear/frame/line fields.
- `DIG1_*` macros describe digital frontend/backend instance 1. Fields cover source and stereo sync selection, digital bypass, split-link and input-pixel selection, Dolby Vision enable/status, clock and TMDS color-format fields, output CRC control/result, clock/test/random patterns, FIFO watermark/min/depth/underflow state, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet and double-buffer controls, AFMT, backend enable, TMDS control characters, sync characters, DC balancer, generated TMDS control bits, version, and force-disable.
- `DP2_*` macros describe a complete DisplayPort link instance. The block includes link status/training, pixel format, MSA colorimetry/misc/timing/VBID fields, lane config, video stream enable/defer/status, steer FIFO and TU overflow handling, video M/N timing, link framing, HBR2 eye pattern, video stream disable interrupt, DPHY control/training symbols/8b10b/PRBS/scrambler/CRC/fast training, secondary-data controls, audio M/N and timestamp fields, MSE stream allocation and timing fields, MSO controls, DSC enable, DB controls, metadata transmission, GSP8-GSP11, GSP double-buffer status, and ALPM/auxless ALPM controls.
- `DIG2_*` repeats the same digital frontend/backend, HDMI, AFMT, TMDS, CRC, FIFO, test-pattern, version, and force-disable macro families for digital instance 2.
- `DP3_*` begins the next DisplayPort instance. This chunk includes link status/training, pixel format, MSA colorimetry/misc, lane config, video stream control, steer FIFO/TU overflow, DPHY internal control, video timing M/N, link framing, HBR2 eye pattern, video MSA/VBID, video stream disable interrupt, and the first part of DPHY control shifts and masks.

## Control Flow and Programming Model

This chunk has no executable control flow. The hardware programming model is implied by the field names:

- Register helpers elsewhere combine companion register offsets with these masks and shifts to compose MMIO values, extract status fields, update selected bits, poll pending/active bits, and acknowledge interrupts.
- DP secondary-data fields imply a configure-send-poll flow for metadata, GSP, audio, timestamp, DSC, and stream allocation packets. Send, pending, active, deadline-missed, line-reference, and line-number fields expose scheduling and completion state.
- ALPM fields imply a sequence around PHY sleep/wakeup timing: program sleep pattern/repeat/delay/line/frame parameters, request wakeup or sleep, optionally use immediate/hardware modes, and observe pending or interrupt status.
- DP video-stream and DPHY fields imply normal link setup and maintenance: select format/lane/framing/M/N values, enable stream, configure FEC/scrambling/training/test patterns, handle FIFO/TU overflow or stream-disable interrupts, and read status bits.
- DIG/HDMI/TMDS fields imply packet-generation and output-encoding setup: configure frontend source and bypass, enable backend/TMDS/HDMI packet paths, program ACR and generic/infoframe packet schedules, use double-buffer controls, and monitor FIFO/CRC/status registers.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible hardware state categories include:

- DP1 and DP2 secondary packet state for GSP enables, MSO lane enables, packet line scheduling, send/pending/active/deadline status, and double-buffer pending state.
- DP1 and DP2 auxless ALPM state for main-link PHY sleep timing, wakeup LFPS timing, FEC timing, hardware sleep mode, frame/line scheduling, and wakeup interrupt state.
- DIG1 and DIG2 frontend/backend state for source routing, stereo sync, digital bypass, split-link grouping, Dolby Vision metadata status, symbol clock, output CRC, test/random pattern generation, FIFO thresholds/status, and backend enable/disable.
- DIG1 and DIG2 HDMI/AFMT/TMDS state for HDMI enable/deep-color modes, packet sends and line placement, ACR source and CTS/N values, AVI/VBI/infoframe/generic packet scheduling, double-buffer update controls, TMDS control/sync/DC-balance symbols, and generated TMDS control bits.
- DP2 state for link/video format, stream enable and defer status, MSA/VBID parameters, DPHY training/scrambler/CRC/FEC/test modes, secondary stream/audio/metadata packets, MST/MSE stream allocation slots, MSO and DSC controls, and DB/update state.
- DP3 state is only partially represented here: early link/video/MSA/framing/interrupt state plus partial DPHY control fields for lane ATEST selection, FEC, scrambler select, bypass, and skew bypass.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion DCN 3.2.1 register address/base-index headers that define the actual MMIO offsets for `DP1`, `DIG1`, `DP2`, `DIG2`, and `DP3` registers.

Expected consumers are AMDGPU Display Core register-access helpers and block-specific display code that use offset, mask, and shift triples to read, modify, or write hardware registers. This chunk does not define enum values, legal value ranges, reset defaults, units, alignment requirements, write-one-to-clear behavior, latch timing, or power/clock prerequisites.

## Risks

- The chunk starts mid-register. `DP1_DP_GSP8_CNTL` has only `DP_SEC_GSP8_LINE_NUM__SHIFT` and masks visible here; earlier shift definitions and the register comment are in the previous chunk.
- The chunk ends mid-register. `DP3_DP_DPHY_CNTL` only includes shifts and the first three lane ATEST masks through line 32555; remaining masks for lane 3, FEC, status, scrambler, bypass, and skew bypass continue in the next chunk.
- These constants directly define MMIO bit placement. Any incorrect mask or shift can corrupt adjacent fields in the same register and cause display link, packet scheduling, audio, training, DSC/MSO/MSE, ALPM, or HDMI/TMDS failures.
- Many fields are status, interrupt, ack, clear, mask, pending, or active bits adjacent to configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack semantics that are not documented in this header.
- Repeated instance families invite table or copy/paste drift. `DIG1` and `DIG2` are structurally parallel, while `DP2` is complete and `DP3` is only partial in this chunk; consumers should compare adjacent chunks before assuming every instance has the same visible coverage.
- Multi-bit selectors expose width and position only. Meanings for packet source selects, MSA values, pixel encodings, training patterns, DPHY test modes, generic packet lines, MSE/MSO topology, DSC mode, and ALPM timing units must come from driver code or hardware documentation.
- High-bit and full-width masks use `L`-suffixed constants. Downstream code should handle them as unsigned MMIO bitfields rather than relying on signed integer behavior.

## Unresolved Cross-Chunk References

- Lines before 30158 contain the beginning of `DP1_DP_GSP8_CNTL` and earlier DP1 secondary-data/ALPM context needed to understand the full DP1 block.
- Lines after 32555 complete `DP3_DP_DPHY_CNTL` and likely continue through the rest of the DP3 DisplayPort register family.
- Adjacent chunks are required to determine whether DP1, DP2, and DP3 have identical generated layouts outside this range.
- Companion DCN 3.2.1 offset/base-index headers are required to bind these masks and shifts to actual MMIO addresses.
- Driver source outside this header is required to resolve valid values, sequencing, clock/power dependencies, interrupt semantics, double-buffer update behavior, and how these macros are grouped into register tables.

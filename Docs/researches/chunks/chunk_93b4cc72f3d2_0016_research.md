# Chunk Research: chunk_93b4cc72f3d2_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`, lines 37388-39785.

## Scope

This chunk is part of a generated AMD DCN 3.1.6 ASIC register shift/mask header. It contains preprocessor constants only: register field `__SHIFT` values and corresponding bit `MASK` values. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range begins in the middle of `DP2_DP_DB_CNTL`, continues through the tail of the DP2 block, complete `DIG2` HDMI/TMDS digital encoder masks, the full visible `DP3` DisplayPort block, complete `DIG3` HDMI/TMDS digital encoder masks, and the head of the `DP4` DisplayPort block. It ends in the middle of `DP4_DP_DPHY_SCRAM_CNTL`.

## API Surface

The exported API is a macro namespace consumed by AMDGPU Display Core register access code. Macro naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask within the 32-bit MMIO register.

Major register families visible in this chunk:

- `DP2_*` tail fields: double-buffer control status/clear bits, MSA/VBID override fields, secondary metadata packet scheduling, DSC bytes-per-pixel, ALPM sleep/standby control, GSP slots 8-11, and GSP enable double-buffer pending status.
- `DIG2_*`: digital front-end/back-end selection and enables, output CRC, test/random patterns, FIFO reset/status, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffer controls, ACR CTS/N values and readbacks, AFMT clock control, TMDS control-character and DC-balancer fields, DIG version, and force-disable.
- `DP3_*`: DisplayPort link, pixel format, stream enable/status, steer FIFO, MSA timing and VBID fields, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC fields, secondary-data controls, audio M/N fields, MST/MSE slot allocation, MSO controls, DSC control, metadata transmission, double-buffer control, ALPM, GSP slots 8-11, and GSP enable double-buffer status.
- `DIG3_*`: the same digital encoder, HDMI, AFMT, and TMDS macro surface as `DIG2_*`, mirrored for the DIG3 instance.
- `DP4_*` head fields: link status, pixel format, MSA colorimetry, lane config, stream control, FIFO overflow/status, video timing M/N fields, link framing, HBR2 eye pattern, interrupt control, DPHY control, training pattern selection, DPHY symbols, 8b10b control, PRBS control, and the first two scrambler-control shifts.

## Control Flow

There is no runtime control flow in this header fragment. The implied sequencing belongs to code that includes these macros and performs MMIO register access:

- Field writes are composed by shifting values by `*_SHIFT` and masking with `*_MASK`.
- Status paths poll fields such as `*_PENDING`, `*_TAKEN`, `*_STATUS`, `*_ACTIVE`, `*_RESULT_VALID`, `*_OVERFLOW_FLAG`, `*_DEADLINE_MISSED`, and `*_FEC_ACTIVE_STATUS`.
- Event or state transitions are acknowledged through fields ending in `*_ACK`, `*_CLR`, or clear-oriented names such as `DP_DB_TAKEN_CLR`.
- Double-buffered programming is visible in DP DB controls, HDMI DB controls, and GSP enable DB pending status.
- Packet transmission sequencing is represented by enable, send, send-in-idle, send-any-line, line-reference, line-number, pending, active, and missed-deadline fields for DP metadata/GSP and HDMI generic packets.

## State Model

The macros define bit-level views of hardware state in MMIO registers. Important state categories visible here include:

- DP stream/link state: link training completion/status, embedded panel mode, lane count, stream enable/deferred-disable/status, TU and steer FIFO overflow state, video M/N timing, VBID/MSA placement, and enhanced framing.
- DP DPHY state: FEC enable/ready/active status, scrambler selection and bypass, skew bypass, training pattern selection, 8b10b reset/disparity state, PRBS enable/selector/seed, CRC enable/results/MST phase status, fast-training timing/status, and lane symbol pattern fields.
- DP secondary packet state: SEC stream/source enablement, audio packet generation, timestamps, packet allocation, MST/MSE slot allocation and status, MSO enable timing, DSC enablement, metadata packet scheduling, and GSP 8-11 scheduling.
- DP low-power and double-buffer state: ALPM sleep/standby send and pending bits, immediate/line-number controls, link-training switch during video, DP DB pending/taken/lock/disable state, and GSP enable DB pending bits.
- HDMI/DIG state: DIG source selection, start/bypass/pixel selection, Dolby Vision status, symbol/TMDS clock state, output CRC, test patterns, FIFO min/max/error/reset, HDMI deep-color/control/status, metadata/audio/ACR/VBI/infoframe/generic-packet scheduling, and HDMI packet double-buffer state.
- TMDS state: control-character pattern values, feedback/sync selection, sync-character patterns, CTL bit values, DC balancer enable/test/inversion, sync DC-balance character, and per-control-lane generated data selection/delay/inversion/modulation/feedback/pattern output.

## Dependencies

This file provides field encodings only. Correct use depends on matching DCN 3.1.6 register address definitions from the same generated ASIC register family and on AMDGPU display register helper code that combines addresses, shifts, and masks for reads and writes.

Likely consumers are DCN display link encoder, stream encoder, HDMI/DP packet, audio formatter, MST/MSE, DSC, ALPM, CRC/test-pattern, and diagnostics code. The repeated `DIG2`/`DIG3` and `DP2`/`DP3`/`DP4` macro patterns imply that higher-level code selects an instance-specific register table and then applies common field helper logic.

## Risks

- These constants are generated hardware ABI data. A wrong shift or mask can silently write unrelated MMIO bits or misread hardware status.
- The chunk starts and ends inside register definitions. Local-only review misses the first two `DP2_DP_DB_CNTL` shifts before line 37388 and the remaining `DP4_DP_DPHY_SCRAM_CNTL` fields after line 39785.
- Many names describe status or acknowledgement semantics rather than persistent configuration. Misusing `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, or `*_ACTIVE` fields can drop events or race hardware state transitions.
- Repeated instance and slot patterns are easy to transpose by hand, especially `DIG2` versus `DIG3`, `DP2`/`DP3`/`DP4`, HDMI generic packet slots, GSP slots 8-11, MSE SAT entries, and TMDS CTL lane pairs.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, `0xFFF00000L`, and `0x7FFFFFFFL` need unsigned 32-bit-safe handling in consumers.
- Some masks expose overlapping status/control timing fields in the same register. Consumers must preserve unrelated bits on read-modify-write paths.
- The header does not encode access permissions, reset values, write-one-to-clear behavior, or required ordering around vblank, stream disable, link training, DSC, MST, or ALPM transitions.

## Unresolved Cross-Chunk References

- Lines before 37388 contain the beginning of `DP2_DP_DB_CNTL`, including `DP_DB_PENDING` and `DP_DB_TAKEN` shift definitions.
- Earlier chunks contain the rest of the DP2 register block, including SEC, MSE/MSO, DPHY, and GSP slot 0-7 definitions that contextualize the DP2 tail fields here.
- Lines after 39785 contain the rest of `DP4_DP_DPHY_SCRAM_CNTL` and the remaining DP4 DPHY CRC, secondary packet, MSE/MSO, DSC, metadata, DB, ALPM, and GSP definitions.
- Register address macros are outside this `*_sh_mask.h` chunk and must be paired from the corresponding DCN 3.1.6 address header.
- Runtime semantics for read-only bits, write-one-to-clear bits, DB update timing, packet scheduling deadlines, and ALPM/link-training sequencing must be resolved from driver users or hardware documentation.

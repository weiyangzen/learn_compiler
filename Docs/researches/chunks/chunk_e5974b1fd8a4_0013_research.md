# Chunk Research: chunk_e5974b1fd8a4_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 30160-32556

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, loops, branches, locks, allocations, or direct register accesses in this range.

The range starts inside `DP1_DP_ALPM_CNTL`, continues through late DP1 secondary-data-packet and AUX-less ALPM fields, then covers a full `DIG1` display encoder block, a full `DP2` DisplayPort block, a full `DIG2` display encoder block, and the beginning of `DP3` through `DP3_DP_VID_MSA_VBID`.

## Exported APIs and Macro Families

- The file-level API is the generated macro namespace. Each hardware register field is represented as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Fields whose names already include `MASK` produce identifiers such as `*_MASK_MASK`.
- Lines 30160-30337 finish visible `DP1` fields: ALPM sleep and standby controls, GSP8-GSP11 secondary packet controls, per-GSP enable double-buffer pending status, and AUX-less ALPM timing, wakeup, FEC-enable, hardware mode, frame/line, and interrupt fields.
- Lines 30338-30963 define `addressBlock: dcn_dc_dio_dig1_dispdec`. `DIG1` covers front-end selection, stereosync, digital bypass, Dolby Vision, TMDS encoding/color format, output CRC, test/random patterns, FIFO control and calibration, HDMI metadata/control/status, audio/ACR/VBI/infoframe/generic packet scheduling, packet double-buffer controls, ACR CTS/N values and status, AFMT audio clock control, back-end enable/routing/mode/HPD selection, TMDS control characters, DC balancing, sync character patterns, generated TMDS control-bit data, DIG version, and force-disable.
- Lines 30964-31837 define `addressBlock: dcn_dc_dio_dp2_dispdec`. `DP2` includes DisplayPort link status/training, pixel format, MSA colorimetry/misc/VBID, lane count, stream enable/deferred disable/status, steering FIFO and transport-unit overflow handling, DPHY scrambler/FEC/bypass/test/training symbols, PRBS, CRC, MST CRC, fast training, secondary packet control, audio M/N, timestamps, packet framing, MSE rate/SAT/timing/status, DSC and MSO controls, DB control, metadata transmission, ALPM, GSP8-GSP11, GSP enable DB status, and AUX-less ALPM.
- Lines 31838-32463 define `addressBlock: dcn_dc_dio_dig2_dispdec`. `DIG2` mirrors the `DIG1` encoder register layout for the next display encoder instance, including FE/BE routing, HDMI packet generation, ACR, AFMT, TMDS, CRC, FIFO, test pattern, and force-disable fields.
- Lines 32464-32556 begin `addressBlock: dcn_dc_dio_dp3_dispdec`. The visible `DP3` subset covers link status/training, pixel format, MSA colorimetry/misc, lane count, video stream control, steering FIFO/TU overflow, alternate scrambler reset, M/N timing generator, video M/N values, link framing, HBR2 eye pattern enable, and the first two shifts of `DP3_DP_VID_MSA_VBID`.

## Control Flow and Programming Model

This chunk has no executable control flow. The implied programming model is MMIO register composition by consumers elsewhere in AMDGPU Display Core:

- Callers combine a companion register offset with these field masks and shifts to read, compose, update, poll, acknowledge, or clear selected bits.
- DIG encoder programming is staged around source routing, FIFO setup, packet scheduling, HDMI/TMDS mode setup, and BE enable. Several fields are status or double-buffer indicators, so consumers must sequence writes around hardware update boundaries.
- HDMI packet controls expose one-shot send, continuous send, line placement, line reference, update lock disable, and DB pending/taken bits. A typical flow is configure packet content in related registers, program scheduling here, then observe DB pending/taken or error status.
- DP stream programming is split across link configuration, pixel format/MSA setup, M/N timing, stream enable/defer/status, DPHY training/scrambler/FEC, and secondary packet controls.
- CRC/test-pattern controls imply configure-enable-read flows: select source or data pattern, enable capture/generation, wait for result-valid or status, then read result fields from companion registers.
- Interrupt and status flows are visible through fields such as HDMI error ack/mask/int, DP stream-disable int/ack/mask, steering FIFO overflow flag/int/ack/mask, ALPM wakeup interrupt mask/occurred/status/clear, and secondary packet send pending/active/deadline missed.
- ALPM and AUX-less ALPM fields imply low-power link state sequencing: program sleep/wakeup timing, trigger sleep/standby/wakeup/FEC actions, poll pending bits, and optionally use frame/line or immediate modes.

## State Represented

The macros describe hardware register bit layout, not software-owned state. Visible hardware state categories include:

- DP1 late-link low-power and secondary-packet state: ML PHY sleep/standby commands and pending bits, sleep pattern count, sleep/standby line number, GSP8-GSP11 enable/send/line fields, per-GSP enable DB pending bits, AUX-less sleep repeat/delay/interval, wakeup LFPS timing, FEC-enable timing, hardware ALPM mode, frame number, and wakeup interrupt state.
- DIG1/DIG2 encoder state: selected source and stereosync input, digital bypass routing, Dolby Vision enable/missed metadata status, FE/BE symbol-clock status, TMDS pixel/color encoding, output CRC enable/result, test/random pattern generation, FIFO enable/reset/error/calibration levels, HDMI scrambling/deep-color/error handling, HDMI packet scheduling, ACR CTS/N values, AFMT audio clock enable/status, BE mode/HPD/source routing, and TMDS DC-balance/control-character generation.
- HDMI packet state: metadata, audio, ACR, VBI, infoframe, and generic packets 0-14 have send/continuous/line-reference/line-number/update-lock or enable-DB fields. DB status fields track pending/taken/taken-clear/lock/disable and vupdate variants.
- DP2 link and video state: training complete, link status, embedded panel mode, lane count, stream enable/defer/status/keepout, pixel encoding/depth/PPC mode, MSA bytes, M/N timing, idle BS interval, VBID disable, enhanced framing, HBR2 eye pattern, and stream-disable interrupt state.
- DP2 DPHY state: FEC enable/ready/active, scrambler selection and disable/advance controls, bypass/skew bypass, training pattern selection, training symbols, 8b/10b disparity controls, PRBS generation, DPHY CRC configuration/result-valid/readback, MST CRC control/status, fast training interval/caps/send/pattern/status, HBR2 pattern control, BS/SR swap, and DPIA spare.
- DP2 secondary-stream and MST state: SEC stream enable, send/update controls, packet selection, GSP/SST/MST/MSO enable bits, timestamp/audio M/N fields, packet framing, MSE rate update, stream allocation table entries and status, MSO control, DSC control, metadata transmission, and DB status.
- DP3 visible state is partial and limited to the early DisplayPort link/video/DPHY controls listed above; most DP3 DPHY, secondary packet, MST, ALPM, and AUX-less ALPM state is outside this chunk.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and the generated AMD ASIC register naming convention. It must be paired with the matching DCN 3.2.0 register offset/base-index headers to locate actual MMIO addresses for `DP1`, `DIG1`, `DP2`, `DIG2`, and `DP3`.

Expected consumers are AMDGPU Display Core register-access helpers and block-specific code that use offset plus mask/shift triples for read/modify/write operations. This chunk does not define enum values for selector fields, valid ranges, reset defaults, units, access type, volatile semantics, write-one-to-clear behavior, required delays, clock/power prerequisites, or hardware sequencing rules.

## Risks

- The line range starts mid-register. `DP1_DP_ALPM_CNTL` has only later shift macros and all masks visible here; its comment and early shift macros are in the previous chunk.
- The line range ends mid-register. `DP3_DP_VID_MSA_VBID` includes only `DP_VID_MSA_LOCATION__SHIFT` and `DP_VID_VBID_FIELD_POL__SHIFT`; the corresponding masks continue after line 32556.
- These constants define MMIO bit placement. Any incorrect mask/shift, stale generated value, or use with the wrong ASIC version can silently corrupt neighboring fields in display link, packet, timing, power, or interrupt registers.
- Many registers mix configuration, status, ack, clear, mask, pending, and active bits. A naive read/modify/write can accidentally clear events, acknowledge interrupts, trigger sends, or preserve stale pending bits unless the consumer follows register-specific semantics from hardware docs or driver conventions.
- Multi-bit selectors expose only position and width. Legal values for source select, stereosync select, TMDS color/depth, packet selectors, DPHY training patterns, PRBS type, CRC selector, MSO/MSE fields, and ALPM timing modes must be resolved elsewhere.
- Repeated instance families (`DIG1`/`DIG2`, `DP1`/`DP2`/`DP3`) invite copy/paste assumptions. Visible DP3 is only a prefix of the full DP layout, and DP1 is only a suffix in this chunk, so instance consistency cannot be fully established from this range alone.
- High-bit masks such as `0x80000000L` and full high-byte fields rely on unsigned-style MMIO operations. Consumers should avoid signed integer assumptions when shifting, masking, or comparing values.
- Fields with names like `*_DB_PENDING`, `*_DB_TAKEN_CLR`, `*_SEND_PENDING`, `*_ACTIVE`, and `*_DEADLINE_MISSED` indicate hardware synchronization points; missing polls or clears can create frame-boundary races, dropped packets, or hard-to-reproduce display bring-up failures.

## Unresolved Cross-Chunk References

- Previous lines are needed for the beginning of `DP1_DP_ALPM_CNTL`, including the register comment and early shift definitions for sleep/standby send and pending fields.
- Following lines are needed to complete `DP3_DP_VID_MSA_VBID` masks and the rest of the `DP3` DisplayPort block, including DPHY, secondary packet, MSE/MSO/DSC, metadata, ALPM, GSP, and AUX-less ALPM fields.
- Companion DCN 3.2.0 address headers are required to bind these masks to actual MMIO register offsets and base indices.
- Driver source outside this header is required to resolve enum meanings, field value units, legal ranges, write/clear semantics, latch timing, double-buffer update behavior, and power/clock-domain ordering.
- Adjacent generated chunks are required to compare complete `DP1`, `DP2`, and `DP3` layouts, and to confirm that `DIG1` and `DIG2` remain instance-identical beyond the visible macro names.

# Chunk Research: chunk_2848bb3794ce_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 30212-32651

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range starts at the tail of the `OTG3` timing generator fields, covers OPTC miscellaneous and memory-power registers, then covers a complete `DP0` DisplayPort register family, a complete `DIG0` digital encoder/HDMI/HDCP/TMDS family, and the beginning of the `DP1` DisplayPort family through a partial `DP1_DP_MSO_CNTL1` definition.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each hardware field is represented as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; fields whose hardware name already includes `MASK` produce names such as `*_MASK_MASK`.
- `OTG3_*` tail macros cover constant DTO modulo, horizontal duplicate request mode, pipe update pending status for flip/DC/cursor/vupdate keepout, p-state keepout/extend/unblank/min-width fields, and an OTG spare register.
- OPTC miscellaneous macros cover `GSL_SOURCE_SELECT`, `OPTC_DLPC_CONTROL`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`. These expose global swap lock ready/timing source selection, display clock gate/status/test-clock fields, ODM memory power force/disable/mode/status fields for memory banks 0-7, and spare bits.
- The `dcn_dcec_optc_optc_dcperfmon_dc_perfmon_dispdec` address block marker appears but has no register field macros in this chunk.
- `DP0_*` is a complete DisplayPort instance in this range. It covers link training/status, pixel format and MSA fields, lane config, video stream enable/defer/status, steer FIFO reset/overflow interrupt handling, video M/N timing, link framing, HBR2 eye/test pattern controls, video stream disable interrupts, DPHY controls/training symbols/8b10b/PRBS/scrambler/CRC/fast training, TU overflow and size, pixel-format double buffering, content-protection link verification pattern, secondary packet/audio/timestamp controls, MSE and MSO stream allocation, metadata transmission, ALPM and auxless ALPM controls, GSP8-GSP11 packet slots, GSP enable double-buffer status, stream/link symbol counters, and panel replay tunneling optimization controls.
- `DIG0_*` is a complete digital frontend/backend and HDMI/TMDS/HDCP instance in this range. It covers frontend source/stereo/bypass selection, frontend clock/reset/status, enable, output CRC, test/random pattern generation, FIFO control/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet scheduling, HDMI double-buffer controls, ACR CTS/N programming and status for 32/44/48 kHz families, AFMT audio clock control, backend clock/reset/source/HPD and enable control, HDCP interrupt/status/I2C/local receiver data/DP status/clock/engine select fields, TMDS sync/control/DC-balance/generator fields, and DIG version.
- The `dcn_dcec_dio_dig0_hdcp2_hdcp2_dispdec` address block marker appears but contributes no field macros in this chunk.
- `DP1_*` begins the next DisplayPort instance and repeats the early-to-mid `DP0` layout through `DP1_DP_MSO_CNTL1`. Visible fields include link/video/MSA/lane/stream/FIFO/DPHY/TU/pixel-format/secondary-audio/MSE/MSO controls and status. The chunk ends before all `DP1_DP_MSO_CNTL1` masks are visible.

## Control Flow and Programming Model

This header has no executable control flow. The programming model is implied by field names and by how AMDGPU Display Core register helpers use generated shift/mask headers:

- Register access code elsewhere combines companion MMIO offsets with these masks and shifts to compose writes, extract status fields, update selected fields, poll pending bits, and acknowledge interrupt/status conditions.
- OTG3 and OPTC fields imply timing and synchronization maintenance around pipe updates, vupdate keepout, p-state keepout, global swap lock source selection, and ODM memory power control.
- DP stream setup is represented as a sequence of format/lane/MSA/framing/M/N programming, stream enable/defer control, DPHY training/scrambler/FEC/test pattern configuration, FIFO/TU monitoring, and status/interrupt acknowledgement.
- DP secondary-data programming uses enable/send/pending/active/deadline/line-number fields for audio, ASP/ATP/AIP/ACM/ISRC/MPG/GSP packets, metadata packets, MSO packet enables, and GSP slots 0-11.
- MST/MSE and MSO fields imply allocation-table programming, rate update, slot count/source/encryption setup, update triggering, status verification, and link timing observation.
- ALPM and auxless ALPM fields imply sleep/wakeup sequencing: program sleep repeats/delays/intervals/hold times/line numbers, request sleep or standby, request wakeup or FEC enable, optionally use immediate or hardware mode, then observe pending, state, or wakeup interrupt bits.
- DIG0/HDMI/TMDS fields imply encoder setup: select frontend source, configure clocks/resets/FIFO/test patterns, enable backend/HDMI/AFMT/TMDS paths, program HDMI packet schedules and ACR values, use double-buffer controls, and read status/CRC/HDCP/I2C results.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- OTG3 timing/update state for constant DTO, duplicate request mode, flip/DC/cursor/vupdate pending flags, p-state keepout and unblank behavior, and spare bits.
- OPTC/ODM miscellaneous state for GSL source routing, DLPC snapshot muxing, display clock gating/status, ODM memory bank power force/disable/status, unassigned/vblank power modes, and spare bits.
- DP0 and DP1 link/video state for link training completion, link status, pixel encoding and component depth, lane count, stream enable/defer/status, MSA colorimetry/misc/timing/VBID, M/N timing, HBLANK width, TU size and overflow, and stream/link symbol counters.
- DP0 and DP1 DPHY state for internal scrambler reset selection, FEC enable/readiness/status/ALPM disable behavior, scrambler selection, bypass/skew bypass, training pattern selection, 8b10b state, PRBS seed/selection, scrambler control, CRC enable/control/result/MST phase state, fast training status, BS/SR swap state, and HBR2 pattern control.
- DP0 and DP1 secondary-data state for stream packet enables, audio M/N and readback, timestamps, packet priority/version/channel override, framing windows, collision/audio mute status, metadata transmission, GSP slot line scheduling and send/pending/active/deadline state, GSP enable double-buffer pending state, and packet double-buffer state.
- DP0 and DP1 MST/MSO state for MSE rate, encryption readiness, stream allocation table entries and status, SAT update/keepout, MSE link timing, MSO SST-link count, and per-secondary-packet MSO enables.
- DP0 ALPM/auxless ALPM state for main-link PHY sleep/standby commands, pending bits, sleep pattern count, scrambled-zero controls, line references, wakeup and FEC line scheduling, hardware ALPM mode, current state, frame number, and wakeup interrupt state.
- DIG0 encoder state for source routing, stereo sync gating, digital bypass, frontend/backend clocks and resets, enable bits, output CRC settings/result, static/random test patterns, FIFO thresholds/status/errors, HDMI stream/control/status, packet scheduling, generic packet immediate sends and pending bits, HDMI double-buffer pending/taken/lock/disable state, ACR CTS/N values and readback, AFMT audio clock state, HDCP auth/I2C/local data/status state, TMDS control/sync/DC-balance state, generated TMDS control bits, and DIG type.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion DCN 4.1.0 register address/base-index headers that define the actual MMIO offsets for `OTG3`, `GSL_SOURCE_SELECT`, OPTC/ODM misc registers, `DP0`, `DIG0`, and `DP1`.

Expected consumers are AMDGPU Display Core register-access helpers and block-specific display code that use offset, mask, and shift triples to read, modify, or write hardware registers. This chunk does not define enum values, legal value ranges, reset defaults, units, alignment requirements, write-one-to-clear behavior, latch timing, or power/clock prerequisites.

## Risks

- The constants directly define MMIO bit placement. A wrong mask or shift can corrupt adjacent fields and cause display timing, link training, secondary packet, audio, HDCP, ALPM, or HDMI/TMDS failures.
- Many fields are status, interrupt, ack, clear, mask, pending, active, or double-buffer bits adjacent to normal configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack semantics that are not documented in this header.
- `ODM_MEM_PWR_CTRL2` is present only as a comment with no field macros in this range, which may be intentional reserved/generated output or may be defined elsewhere by address-only headers.
- The `dcn_dcec_optc_optc_dcperfmon_dc_perfmon_dispdec` and `dcn_dcec_dio_dig0_hdcp2_hdcp2_dispdec` address block markers have no visible field definitions here. Tools should not infer that the hardware blocks are absent.
- Repeated instance families invite table or copy/paste drift. `DP1` mirrors `DP0` at the beginning, but this chunk only covers `DP1` through part of MSO control, so instance comparisons require adjacent chunks.
- Multi-bit selectors expose width and position only. Meanings for source selects, lane counts, pixel encodings, packet types, DPHY training/test modes, MSE/MSO stream topology, ALPM timing units, HDCP status values, and TMDS generator modes must come from driver code or hardware documentation.
- High-bit and full-width masks use `L`-suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`. Downstream code should treat these as unsigned MMIO bitfields and avoid signed-integer assumptions.

## Unresolved Cross-Chunk References

- Lines before 30212 contain the earlier `OTG3` timing generator definitions needed to understand the full OTG3 block.
- Lines after 32651 complete `DP1_DP_MSO_CNTL1`; the visible range includes shifts through `DP_MSO_SEC_ISRC_ENABLE__SHIFT` and masks through `DP_MSO_SEC_GSP7_ENABLE_MASK`, but the `DP_MSO_SEC_MPG_ENABLE_MASK` and `DP_MSO_SEC_ISRC_ENABLE_MASK` definitions are outside this chunk.
- Later chunks likely continue the rest of the `DP1` register family, including DB controls, metadata transmission, ALPM/auxless ALPM, GSP8-GSP11, symbol counters, and any DP1 panel replay fields analogous to `DP0`.
- Adjacent chunks are needed to compare whether `DP0` and `DP1` have identical generated layouts outside this range.
- Companion DCN 4.1.0 offset/base-index headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver source outside this header is required to resolve valid values, register sequencing, clock/power dependencies, interrupt clear semantics, double-buffer update behavior, and how these macros are grouped into register tables.

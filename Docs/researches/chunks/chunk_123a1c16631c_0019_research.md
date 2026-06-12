# Chunk Research: chunk_123a1c16631c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 44405-46833

## Scope and Role

This chunk is a generated AMD DCN 3.0.0 register-field shift/mask header slice. It contains preprocessor constants only: visible entries are `#define` macros for register field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no C functions, structs, variables, inline helpers, branches, loops, or executable statements in this range.

The range starts in the tail of `DIG3_HDMI_GENERIC_PACKET_CONTROL10`, then completes the remaining `DIG3` HDMI/TMDS/back-end field masks, covers the `DP3` DisplayPort block, covers `VPG4`, `AFMT4`, `DME4`, and most of `DIG4`, and ends at the end of `DP4_DP_MSO_CNTL`. The next `DP4_DP_MSO_CNTL1` register begins immediately after the chunk.

## Visible APIs and Register Surfaces

The exported API surface is the macro namespace consumed by AMDGPU display register access code. Visible macro families include:

- `DIG3_HDMI_GENERIC_PACKET_CONTROL10` tail masks for generic packet double-buffer pending bits 10-14.
- `DIG3_HDMI_DB_CONTROL`, `DIG3_HDMI_ACR_*`, `DIG3_AFMT_CNTL`, `DIG3_DIG_BE_*`, `DIG3_TMDS_*`, `DIG3_DIG_VERSION`, `DIG3_DIG_LANE_ENABLE`, and `DIG3_FORCE_DIG_DISABLE`, describing HDMI double-buffering, HDMI audio clock regeneration CTS/N values, audio-format clock gate/status, DIG back-end source/mode/HPD selection, TMDS sync/control/DC-balancer/pattern generation, lane enables, and forced DIG disable.
- `DP3_DP_*` field macros for DisplayPort link control, pixel format, MSA colorimetry/misc/timing, stream control, steering FIFO, video timing and M/N values, link framing, VBID, interrupts, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N, Multi-Stream Encoding rate and slot allocation, MSO controls, DSC controls, metadata transmission, ALPM, GSP8-GSP11 controls, and generic packet double-buffer status.
- `VPG4_VPG_*` macros for generic packet access/data, GSP frame and immediate update control, generic status, memory power control, ISRC access/data, and MPEG infoframe payload registers.
- `AFMT4_AFMT_*` macros for VBI/audio packet controls, HDMI/DP audio infoframe payload words, IEC 60958 channel-status words, audio CRC control/result, audio ramp generation, AFMT status, audio source control, infoframe control, and AFMT memory power state.
- `DME4_DME_*` macros for dynamic metadata engine control and memory power control.
- `DIG4_*` macros for DIG front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI general control, HDMI double-buffering, HDMI ACR status, AFMT clock control, DIG back-end controls, TMDS controls, lane enables, and force-disable.
- `DP4_DP_*` macros through `DP4_DP_MSO_CNTL`, structurally parallel to the early `DP3` DP block for link, stream, DPHY, secondary-data, audio, MSE, status, MSA timing, and MSO primary controls.

## Control Flow

There is no local control flow. Runtime behavior is indirect: external AMDGPU display code includes this header, selects companion register offset macros from address headers, and uses these shift/mask definitions to compose, update, or decode 32-bit memory-mapped register values.

The implied operational flows are hardware programming sequences outside this chunk: HDMI/AFMT setup, TMDS configuration, DisplayPort link training, packet scheduling, audio timestamp/M/N programming, MST/MSE slot allocation, DSC/MSO setup, ALPM configuration, generic packet double-buffer commits, and CRC/status polling. This header only supplies the bit layout constants needed by those flows.

## State and Data Model

All state represented here is hardware register state. The chunk itself has no mutable software state and performs no initialization.

Each `__SHIFT` macro gives the least-significant bit of a named field. Each `_MASK` macro gives the occupied bit range in a 32-bit register word. Repeated patterns expose single-bit enables/status flags, small enumerated selectors, full or partial payload words, counters, line numbers, M/N audio and video timing values, CRC results, lane enables, secondary packet controls, and memory power states.

Important visible hardware state groups are:

- HDMI and TMDS state for DIG3/DIG4: packet double-buffer pending/taken/lock/disable flags, ACR CTS/N values for 32/44/48 kHz families and status readback, HDMI control/status bits, generic packet enables and line scheduling, GC/color-depth controls, TMDS control characters, DC balancing, sync patterns, and test-pattern generation.
- DIG routing and link state: front-end source selection, pixel mode/rate controls, back-end DIG enable/status, mode selection, HPD selection, lane enable masks, FIFO status, CRC output controls/results, and force-disable bits.
- DisplayPort state for DP3/DP4: link-rate/lane/framing fields, stream enable/status, pixel encoding and component depth, MSA timing/colorimetry/misc/VBID fields, video M/N values, DPHY training/scrambler/CRC/fast-training controls, and interrupt/status bits.
- Secondary data packet state: stream/audio/GSP/metadata send controls, pending/deadline status, line references and line numbers, framing windows, collision/audio mute state, packet coding/version/channel-count fields, and generic packet update status.
- MST/MSO/MSE state: MSE rate numerator/denominator, update pending flags, SAT source and slot-count fields with matching status readbacks, link timing, blank/timestamp/zero-encoder controls, MSO number of SST links, and secondary packet enables.
- Audio and AFMT state: AFMT clock enable/status, audio packet controls, IEC 60958 status words, audio infoframe payload fields, ramp generator settings, CRC controls/results, source selection, and AFMT memory power.
- VPG/DME state: packet memory access/data windows, GSP frame/immediate update controls, ISRC/MPEG payload fields, generic packet status, and memory power controls.

## Dependencies

This chunk has no direct dependency beyond C preprocessing, but the macros are meaningful only as part of the generated AMD register-header contract:

- Companion DCN 3.0.0 register address headers provide the actual register offsets for the names whose fields are described here.
- AMDGPU display code relies on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when using generated register lists and `REG_GET`/`REG_SET`/`REG_UPDATE`-style helpers.
- Numeric values depend on AMD's ASIC register database for DCN 3.0.0. This `_sh_mask` header does not include reset values, access modes, enumerated meanings, or programming order requirements.
- Conceptual dependencies include HDMI/DP packet formats, DisplayPort link training and MSA timing, TMDS encoding, HDMI ACR audio clocking, IEC 60958 channel status, DP secondary data packet scheduling, MST/MSO/MSE allocation, DSC, ALPM, and AMD DCN display pipe routing.

## Risks and Invariants

- This is hardware ABI metadata. A wrong bit position or mask can silently program the wrong field, fail to set a required control, clear unrelated bits, or misread a hardware status.
- `__SHIFT` and `_MASK` pairs must remain aligned. For example, a field shifted to bit 16 must have a mask beginning at bit 16 with the correct width.
- Macro names are API. Renaming or deleting a generated macro can break consumers even if the numeric value is unchanged.
- DIG3/DIG4 and DP3/DP4 blocks are largely mirrored instance families. Differences should be assumed intentional only if they match the ASIC source database; otherwise missing fields or nonparallel masks are suspicious.
- Read/status fields and write/control fields are not distinguished by this chunk. External code must know which fields are read-only, write-one-to-clear, latched, double-buffered, or timing-sensitive.
- Double-buffer and update-pending fields (`*_DB_*`, `*_UPDATE*`, `*_PENDING*`, `*_TAKEN*`) imply sequencing constraints that are not visible here. Incorrect use can race packet updates or hardware vertical-update windows.
- DPHY, link-training, scrambler, CRC, DSC, ALPM, MSO, and MSE fields affect live link behavior. Incorrect writes can disrupt display output or audio/metadata delivery.
- Memory power fields for VPG, AFMT, and DME expose power-gating state/control but this slice does not show allowed transitions or polling requirements.
- Several fields represent reserved, debug, test, or status-like hardware behavior by naming convention only; software should not infer safe write behavior from mask availability.

## Unresolved Cross-Chunk References

- `DIG3_HDMI_GENERIC_PACKET_CONTROL10` begins before line 44405. This chunk only includes masks for `HDMI_GENERIC10_EN_DB_PENDING` through `HDMI_GENERIC14_EN_DB_PENDING`; earlier shifts and masks for the same register are in the previous chunk.
- The full `DIG3` display/HDMI/VPG/AFMT context begins before this range. This slice only shows the end of the DIG3 HDMI generic packet controls and later DIG3 back-end/TMDS/DP3 sections.
- `DP4_DP_MSO_CNTL1` starts immediately after line 46833, followed by `DP4_DP_DSC_CNTL` and later DP4 secondary-packet controls. The corresponding DP3 versions are visible in this chunk, but the DP4 continuation is outside this range.
- Register offsets, reset values, field enumerations, legal state transitions, and access permissions are not present in this `_sh_mask` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.

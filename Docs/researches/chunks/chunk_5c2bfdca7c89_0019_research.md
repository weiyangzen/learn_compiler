# Chunk Research: chunk_5c2bfdca7c89_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 44210-46617

## Scope and Role

This chunk is a generated AMD DCN 3.1.4 register field mask header slice. It contains preprocessor constants only: visible hardware fields are exported as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. There are no C functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The range starts inside the `DP3_DP_DPHY_8B10B_CNTL` register, after its shift definitions and first mask, then covers the rest of the DIG3 DisplayPort secondary-data/MSE/MSO/AUX-less ALPM surface, the DIG4 VPG/AFMT/DME/DIG/HDMI/TMDS surface, and the beginning of the DIG4 DisplayPort surface. It ends inside `DP4_DP_GSP8_CNTL`, before several remaining GSP8 mask definitions and before the later DP4 GSP9-GSP11 blocks.

## Visible APIs and Register Surfaces

The exported API is the macro namespace consumed by AMDGPU display register access code. Major visible families are:

- `DP3_DP_*` tail definitions for DisplayPort instance 3, including DPHY PRBS/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N readback, MSE rate and stream allocation tables, MSO controls, DSC enable, DB/vupdate handshakes, VBID overrides, metadata transmission, ALPM, AUX-less ALPM, and GSP8-GSP11 packet scheduling.
- `VPG4_VPG_*` generic packet and video packet generator fields for generic packet data access, frame/immediate GSP update controls for generic packets 0-11, generic status, memory power state, ISRC packet access/data, and MPEG infoframes.
- `AFMT4_AFMT_*` audio formatter fields for VBI/audio packet controls, audio infoframes, IEC 60958 channel-status words, audio CRC control/results, ramp generator controls, formatter status, source selection, infoframe control, and AFMT memory power.
- `DME4_DME_*` display metadata engine fields for metadata source/requestor selection, enable, stream type, double-buffer pending/taken/clear/disable flags, transmission-missed status/clear, and DME memory power control.
- `DIG4_*` frontend/backend display encoder fields, output CRC, test/random/clock patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GCP and DB controls, HDMI ACR values/status, AFMT enable, TMDS control-character and DC-balancer controls, version, and forced disable.
- `DP4_DP_*` beginning of DisplayPort instance 4, including link status/configuration, pixel format, colorimetry, video stream and timing, steer FIFO, DPHY controls/symbols/8b10b/PRBS/scrambler/CRC/fast training, secondary data/audio/MSE/MSO/DSC/DB/VBID/metadata/ALPM controls, and a partial `DP4_DP_GSP8_CNTL`.

These macros are not callable APIs, but they are source-level ABI for register-table code and `REG_GET`/`REG_UPDATE` style helpers. The naming convention binds register names, field names, shifts, and masks together.

## Control Flow

There is no local control flow in this chunk. The file contributes compile-time numeric constants used by external display driver code to compose, update, and decode memory-mapped register values.

Runtime sequencing is implicit in consumers outside this file. For example, external code may program DPHY link training before enabling a stream, configure VPG/AFMT/DME packet generation before DB updates, or poll pending/taken/status bits after writes. This chunk only defines bit positions and masks; it does not encode ordering, access modes, polling loops, write-one-to-clear behavior, or reset/default values.

## State and Data Model

The represented state is hardware register state, not RAM-backed program state. Each `__SHIFT` macro gives a field's least-significant bit position, and each `MASK` macro gives the occupied bit range in a 32-bit register value.

Important state groups visible in this range include:

- DP3/DP4 link and PHY state: training status, DPHY bypass/skew/scrambler, PRBS generation, CRC capture, MST CRC phase status, HBR2 pattern control, fast training request/status, link framing, MSA/VBID fields, and video timing.
- DP secondary packet state: stream/ASP/ATP/AIP/ACM/GSP/MPG enable bits, GSP line references and line numbers, send/pending/active/deadline-missed flags, GSP enable double-buffer disable/status, and metadata packet enable/line controls.
- DP audio and stream-allocation state: audio N/M values and readback, packet coding/version/channel count controls, MSE rate controls, SAT slot/count tables, SAT update handshakes, link timing, and MSO/DSC controls.
- Power and update handshakes: DP and HDMI double-buffer pending/taken/clear/lock/disable fields, VPG/AFMT/DME memory power force/disable/state fields, AFMT/DME metadata DB controls, and ALPM/AUX-less ALPM sleep/wakeup interrupt state.
- HDMI/TMDS state for DIG4: packet controls, generic packet enables, send triggers and pending/deadline flags, ACR packet generation and N/CTS values, guard-band/control-character fields, TMDS sync and DC-balance fields, and forced disable.
- VPG/AFMT/DME packetization state: indexed generic packet data bytes, frame/immediate update controls for many GSP packet slots, audio channel status/infoframe payload fields, MPEG/ISRC payload data, metadata requestor selection, and missed-transmission status.

The DP3 and DP4 blocks are structurally parallel for many register groups, but the chunk contains only the tail of DP3 and only a partial DP4 GSP8 block. DIG4 VPG, AFMT, DME, HDMI, and TMDS blocks are full instance-specific macro groups within this slice.

## Dependencies

The chunk has no direct C dependency beyond the C preprocessor. Practical dependencies are generated-header contracts:

- Companion DCN 3.1.4 address headers provide register offsets. This `_sh_mask` file only provides field bit layouts.
- AMDGPU display code depends on exact macro names and values when using generated register access tables, register-offset structs, and `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent field helpers.
- Numeric values depend on the AMD ASIC register database for DCN 3.1.4. The chunk does not carry access permissions, reset values, enumerated field meanings, clock-domain rules, or legal programming sequences.
- Conceptual dependencies include DisplayPort main-link training, MST/MSE/MSO scheduling, DSC, DP secondary data packet rules, HDMI infoframe/generic packet handling, HDMI ACR/audio formatting, TMDS encoding controls, VPG packet buffers, DME metadata delivery, and display memory-power management.

## Risks and Invariants

- This is hardware ABI metadata. Any wrong bit shift or mask can silently program the wrong field or misread a status bit.
- `__SHIFT` and `MASK` pairs must remain consistent. A shift at bit `0x10` must have a mask whose least-significant set bit is bit 16 and whose width matches the hardware field.
- Macro names are part of the driver source contract. Renaming or removing a macro can break consumers even when the numeric value is unchanged.
- Mirrored DP3/DP4 register families should remain structurally aligned unless the ASIC database intentionally differs. MSE, MSO, SEC, DB, VBID, metadata, ALPM, and DPHY groups are especially repetitive.
- Status, pending, taken, active, deadline-missed, clear, and ACK fields are mixed with ordinary configuration bits. This header does not indicate read-only, write-one-to-clear, or latch semantics, so consumers must get those semantics elsewhere.
- Packet and metadata controls involve scheduling by line number, any-line flags, send triggers, and double-buffer controls. Incorrect field use can miss vertical/horizontal timing deadlines or transmit stale secondary data.
- DPHY, link-training, ALPM, DSC, and MSO fields are hardware-sensitive. Incorrect writes may destabilize link bring-up, stream timing, power-state transitions, or multi-stream allocation.
- Several names expose reserved-like or spare surfaces such as `DP*_DP_DPIA_SPARE` and generic data payload fields. Their presence as masks does not imply unrestricted software use.

## Unresolved Cross-Chunk References

- Lines before 44210 contain the comment, all shift definitions, and the `DPHY_8B10B_RESET_MASK` for `DP3_DP_DPHY_8B10B_CNTL`. This chunk only includes `DPHY_8B10B_EXT_DISP_MASK` and `DPHY_8B10B_CUR_DISP_MASK`.
- The start of the broader `dce_dc_dio_dp3_dispdec` address block and earlier DP3 link/video/DPHY field groups are outside this range.
- Lines after 46617 complete `DP4_DP_GSP8_CNTL` with the remaining masks for `SEND_ANY_LINE`, `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, and `LINE_NUM`, then continue into DP4 GSP9-GSP11 and later register groups.
- Register offsets, reset values, access types, legal values, and programming order are not present in this `_sh_mask` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.

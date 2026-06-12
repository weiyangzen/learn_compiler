# Chunk Research: chunk_4cd2b5108b61_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 44571-46994

## Scope

This chunk is a generated-style AMD DCN 2.0 register bitfield header segment. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, enums, includes, or executable statements in this range.

The range starts in the middle of the `DIG3_TMDS_STEREOSYNC_CTL_SEL` register definition, covers the tail of DIG3, a complete DP3 DisplayPort block, a complete DIG4 digital-output block, a complete DP4 DisplayPort block, and ends after the `DIG5_DIG_FE_CNTL` field masks.

## APIs and Defined Surface

The public surface is macro-only. Each register field is exposed through generated names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for AMDGPU/DC register helpers that combine a register address from a companion offset header with shift/mask constants from this header. This chunk supplies bit packing metadata, not register addresses or legal field values.

Major visible groups:

- `DIG3_*`: tail of digital encoder instance 3 fields, including TMDS sync/control patterns, TMDS DC balancer controls, per-control-bit generation settings, DIG version and lane enable, AFMT audio clock, generic VBI packet update bits, HDMI generic immediate-send bits, and force-disable control.
- `DP3_*`: DisplayPort instance 3 fields for link status/training, pixel format, MSA colorimetry/misc/timing, stream enable/status, steering FIFO overflow, video M/N timing, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packets, audio M/N/timestamps, MST/MSE slot allocation, MSO, DSC, generic sideband packet scheduling, double-buffering, VBID overrides, metadata transmission, DSC bytes-per-pixel, and ALPM link sleep/standby control.
- `DIG4_*`: digital encoder instance 4 fields covering front-end source selection, output CRC/test pattern/FIFO status, HDMI metadata/generic/audio/ACR/VBI/infoframe/GC controls, DME controls, AFMT ISRC/MPEG/generic/audio/IEC60958/ramp/status/CRC controls, back-end selection/enable, TMDS controls, lane enable, audio clock, generic VBI packet update bits, HDMI generic immediate-send bits, and force-disable control.
- `DP4_*`: DisplayPort instance 4 mirrors the DP3 register set with the same link, video, DPHY, secondary-data, MST/MSE, MSO, DSC, metadata, double-buffering, VBID, and ALPM field families under the `DP4_` prefix.
- `DIG5_DIG_FE_CNTL`: start of digital encoder instance 5, limited in this chunk to front-end source/stereosync/start/bypass/input-pixel/Dolby Vision/symbol-clock/TMDS pixel encoding and color-format fields.

## Control Flow

There is no runtime control flow here. The only ordering is structural: a `//REGISTER` comment identifies a register, then its `__SHIFT` macros and `_MASK` macros are listed.

Operational flow is only implied by field names. Examples include enable/status pairs, pending bits, acknowledge/clear fields, immediate-send controls, double-buffer update controls, deadline-missed flags, link-training controls, and sleep/standby request-pending fields. Driver code outside this header performs the actual read-modify-write, polling, interrupt acknowledgement, link-training, packet scheduling, and audio/video programming sequences.

The chunk also shows repeated-instance layout as an important contract. `DP3_*` and `DP4_*` have parallel register families, and the DIG3/DIG4 TMDS and AFMT tail fields use matching naming patterns where the hardware instance supports the same function.

## State and Data Model

The represented state is packed 32-bit hardware register state:

- Link and stream state: DP link training complete/status, embedded panel mode, lane count, pixel encoding, component depth, stream enable/status, change keepout, TU/steering FIFO overflow, and link framing.
- Timing and main-stream attributes: MSA misc bytes, MSA timing parameters, VBID override fields, video M/N controls, video interrupt timing, and double-buffer state.
- PHY and training state: DPHY control, lane symbol values, 8b/10b controls, PRBS, scrambler reset/disable, CRC setup/results, MST CRC controls, fast-training request/status, HBR2 pattern controls, and bit/symbol swap controls.
- Secondary packet and audio state: SDP/ASP/ATP/AIP/ACM/ISRC/MPG/GSP send bits, pending/deadline flags, line numbers, active/idle send status, framing bytes, audio M/N and timestamp fields, audio info and IEC60958 channel status in the DIG4 AFMT/HDMI groups.
- MST/MSO/DSC state: MSE rate and slot allocation tables/status, update controls, link timing, MSO secondary stream enables, DSC mode/slice width, and DSC bytes-per-pixel.
- HDMI/TMDS/DIG state: DIG source and back-end routing, front-end and back-end symbol clocks, lane enables, TMDS control characters and generated control-bit behavior, DC balancer settings, HDMI generic packet scheduling, ACR, VBI/infoframe, guard band, deep color, and metadata packet controls.
- Power/low-power state: AFMT audio clock enable/on, force-DIG-disable, ALPM sleep/standby sends and pending bits, and line-number scheduling for low-power transitions.

Masks use `L`-suffixed constants and often reach high bits such as `0x80000000L` or full upper-half fields. Consumers should treat these as 32-bit register masks and avoid signed arithmetic assumptions.

## Dependencies

- Correct use depends on companion DCN 2.0 register address headers, normally with matching register names but without field suffixes.
- AMDGPU/DC register helper macros must pair each field's `*_MASK` with its matching `*__SHIFT` when encoding or extracting bitfield values.
- Hardware semantic details are outside this chunk: reset values, read/write permissions, write-one-to-clear behavior, legal enum values, timing requirements, and side effects are not defined by these macros.
- The DIG/DP instance numbering must align with resource tables and link encoder mappings elsewhere in the driver. A `DP3_` field is not interchangeable with a `DP4_` field even when the bit layout is identical.
- The line range is part of a larger generated header, so adjacent chunks are needed for complete DIG3 and DIG5 register families.

Likely consumers include AMD display link encoder, stream encoder, HDMI/DP packet, audio/AFMT, MST/MSO, DSC, DisplayPort link-training, and register-trace/debug code that uses generated DCN 2.0 masks.

## Risks and Edge Cases

- Boundary truncation: line 44571 contains only the `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL_MASK` macro. Its comment and shift macro are in the previous chunk.
- Boundary truncation: the chunk ends immediately after `DIG5_DIG_FE_CNTL`; the rest of DIG5, including output CRC, test pattern, FIFO, HDMI, AFMT, TMDS, and DP5-adjacent blocks, is expected in the following chunk.
- Repeated DP3/DP4 definitions are easy to confuse. A wrong instance prefix can compile while programming the wrong DisplayPort engine.
- Side-effect fields are not self-describing enough for safe standalone use. Names such as `ACK`, `CLR`, `RESET`, `PENDING`, `DEADLINE_MISSED`, `SEND`, `SEND_ACTIVE`, and `SLEEP_SEND` require external sequencing rules.
- Packet update and immediate-send fields have paired pending/status bits. Incorrect polling or update timing can lead to stale HDMI/DP infoframes, missed secondary packets, or frame-boundary races.
- DPHY training, scrambler, CRC, and fast-training fields are link-sequencing-sensitive. Misordered writes can break link training or corrupt diagnostic reads.
- MST/MSO/DSC fields encode source IDs, slot counts, slice width, and packet enables. These must stay consistent with bandwidth/link calculations and stream allocation code outside this generated header.
- High-bit and full-width masks with `L` suffixes can be fragile if downstream code stores them in signed scalar types or performs unguarded shifts.

## Unresolved Cross-Chunk References

- The start of `DIG3_TMDS_STEREOSYNC_CTL_SEL` is outside this chunk; the preceding chunk should contain its `__SHIFT` macro and nearby DIG3 back-end/TMDS setup fields.
- Earlier DIG3 HDMI/AFMT/TMDS registers precede this range and are needed to reconstruct the complete DIG3 digital encoder surface.
- The following chunk is required to complete the `DIG5` block after `DIG5_DIG_FE_CNTL`.
- Register offsets, base indices, reset values, access permissions, legal enum meanings, and programming sequences must be resolved from paired DCN 2.0 address headers, AMD register specifications, or driver code that consumes these macros.
- DP5 or later DisplayPort instance definitions, if present, are outside this chunk and should be compared with DP3/DP4 for repeated-instance consistency.

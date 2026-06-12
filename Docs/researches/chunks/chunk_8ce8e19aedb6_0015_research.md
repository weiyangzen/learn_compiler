# Chunk Research: chunk_8ce8e19aedb6_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 34703-37101

## Scope

This chunk is a generated-style AMD DCN 3.0.2 ASIC register field shift/mask header segment. It contains preprocessor constants and register-block comments only; it does not define functions, structs, enums, executable statements, storage, or runtime initialization.

The requested range starts inside the `DP0_DP_SEC_CNTL` register, covers the rest of the visible `DP0` DisplayPort secondary-data/audio/MST/DSC/ALPM/GSP definitions, then covers `VPG1`, `AFMT1`, `DME1`, `DIG1`, and most of `DP1`, and ends inside the first `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` mask list.

## APIs And Data Defined

The chunk defines register-field helper macros in two forms:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that field.

The visible API surface is grouped by hardware block comments:

- `DP0_*`: tail of DisplayPort 0 secondary packet control, including SDP enable bits, ISRC/GSP line controls, secondary framing, audio N/M readback, timestamping, ASP packet fields, MST rate/SAT tables and status, DPHY byte-striping/HBR2 controls, MSA timing parameters, MSO controls, DSC enable, double-buffer controls, VBID metadata, ALPM, GSP8-GSP11 controls, and GSP enable double-buffer pending status.
- `VPG1_*`: generic packet indexed access/data bytes, generic packet frame/immediate update bits and pending bits for packet slots 0-14, generic status, memory power controls, ISRC data access, and MPEG infoframe payload words.
- `AFMT1_*`: audio/video infoframe and audio formatter constants for VBI/audio packet controls, channel/speaker/sample info, IEC 60958 status words, CRC control/result/status, ramp generator controls, audio source selection, infoframe control, and AFMT memory power.
- `DME1_*`: dynamic metadata engine control and memory power/status fields.
- `DIG1_*`: DIG front-end/back-end, output CRC, clock/test/random pattern generation, FIFO state, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffering, ACR values/status, AFMT enable, TMDS controls and patterns, DIG version/lane enable, and forced DIG disable.
- `DP1_*`: DisplayPort 1 link, pixel format, MSA/colorimetry/config/video stream/steer FIFO/video timing, link framing, DPHY training/symbol/scrambler/CRC/fast-training, secondary-data/audio/MST/MSO/DSC/ALPM/GSP fields, and GSP enable double-buffer pending status.
- `VPG2_*`: beginning of VPG2 generic packet access/data and frame-update control definitions through `VPG_GENERIC10_FRAME_UPDATE_PENDING_MASK`.

These macros are a compile-time register-field API for MMIO helper code that combines register addresses with masks and shifts to compose read/modify/write values.

## Control Flow

There is no direct control flow in this chunk. The only ordering is textual grouping by generated register comments and address blocks.

The constants imply hardware programming flows in external consumers:

- DisplayPort secondary-data packet programming enables stream/audio/timecode/generic packet classes, configures frame and line timing, asserts send bits, and polls or handles pending/active/deadline-missed status fields.
- MST/MSO flows program rate fractions, stream allocation table entries, SAT update triggers, link timing, and MSO secondary packet enable masks.
- DSC and ALPM flows use enable, bytes-per-pixel, control, debug, powerdown, link-off and auxiliary-wakeup bits around link-state transitions.
- VPG and HDMI generic packet flows write indexed packet data bytes, request frame/immediate updates, and observe pending/double-buffer status.
- AFMT/DIG/TMDS flows program audio packets, CRC/ramp/test patterns, HDMI ACR and generic packet timing, lane enables, and TMDS control symbols.
- DPHY flows program training patterns, symbol generation, scrambling, PRBS, CRC capture, and fast training state.

## State And Data Effects

The chunk itself has no mutable state; every item is a preprocessor constant.

State effects occur only when other code uses the macros for register access:

- `*_ENABLE`, `*_SEND`, `*_UPDATE`, `*_ACK`, `*_RESET`, `*_POWERDOWN`, and `*_FORCE_*` fields can change live display hardware behavior.
- `*_PENDING`, `*_ACTIVE`, `*_STATUS`, `*_READBACK`, `*_RESULT`, and `*_DEADLINE_MISSED` fields expose hardware state, completion, or error conditions.
- Audio, metadata, infoframe, generic packet, and GSP fields affect DisplayPort/HDMI sideband packet transmission.
- DPHY, link-training, scrambling, CRC, lane, and TMDS fields affect the physical or encoded link behavior.
- Memory power fields in `VPG1`, `AFMT1`, and `DME1` affect block-local power state or report power status.

The header does not encode access permissions, reset values, volatile behavior, write-one-to-clear semantics, or sequencing delays.

## Dependencies

This file is protected by `_dcn_3_0_2_SH_MASK_HEADER` and is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides the corresponding register addresses and base indices, such as `mmDP1_DP_LINK_CNTL`.

The macro names and layouts mirror neighboring generated DCN ASIC headers, especially `dcn_3_0_1_sh_mask.h`, and are intended to be consumed by AMD display register-access helper macros/functions that take an address plus field mask/shift definitions. The source tree also contains DCN302 display and DMUB code, but direct inclusion/consumption of this exact mask header is outside the requested chunk and was not visible in the chunk itself.

No external library or kernel API is declared here. Hardware semantics come from the AMD register database and from consuming display-driver code outside this range.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 34703 begins after earlier `DP0_DP_SEC_CNTL` shift definitions, and line 37101 stops before the remaining `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` pending masks.
- Every mask must match its paired shift and field width. A single incorrect bit silently causes wrong MMIO programming.
- Instance prefixes are significant. `DP0` and `DP1`, `VPG1` and `VPG2`, and `DIG1`/`AFMT1`/`DME1` names must not be collapsed even when field layouts repeat.
- This mask header must stay version-matched with `dcn_3_0_2_offset.h`. Combining it with another ASIC version's offset header can target the wrong register or bits.
- Many fields are timing-sensitive or write-sensitive, especially `SEND`, `UPDATE`, `ACK`, `RESET`, power, DPHY training, interrupt/status, and double-buffer pending fields. This header does not document safe programming order.
- Generated all-caps macro names share a global preprocessor namespace, so duplicate names or mixed includes from other ASIC headers can create compile-time conflicts or unintended macro reuse.

## Unresolved Cross-Chunk References

- The start of `DP0_DP_SEC_CNTL` is before this chunk, including the register comment and earlier shift fields for stream/audio/GSP enables.
- The rest of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` continues after this chunk, including pending masks for generic packet slots after 10 and likely subsequent VPG2 registers.
- Register addresses and base indices for all fields are in `dcn_3_0_2_offset.h`, outside this chunk.
- Consumers that sequence DisplayPort, HDMI, AFMT, VPG, DME, DIG, DPHY, and TMDS programming are outside the requested line range.
- Hardware access types, reset values, valid enumerations, interrupt clear semantics, and double-buffer timing rules are not visible in this generated mask segment.

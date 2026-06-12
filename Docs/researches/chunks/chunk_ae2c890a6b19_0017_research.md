# Chunk Research: chunk_ae2c890a6b19_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 40215-42634

## Scope and Role

This chunk is a generated DCN 4.2.0 shift/mask header segment. It contains only C preprocessor constants for hardware register fields: no functions, structs, enums, include directives, conditionals, or executable driver logic.

Within this range there are 2,166 `#define` entries across 2,420 source lines and nine visible `addressBlock` comments. Each field normally appears as a `__SHIFT` macro plus a matching `_MASK` macro. These symbols are consumed with matching register offsets from `dcn_4_2_0_offset.h` by AMDGPU display register-access helpers.

The chunk starts mid-address-block in the tail of `DP0` DisplayPort definitions at `DP0_DP_AUXLESS_ALPM_CNTL3`. Earlier `DP0` link, stream, secondary packet, and initial ALPM fields are outside this line range. The chunk ends inside `DIG2_DIG_TEST_PATTERN`; remaining masks for that register and the rest of the `DIG2`/`DP2` family continue after line 42634.

## Visible API Surface

The public API is entirely macro based. Macro names encode hardware instance, register, field, and whether the value is a shift or mask, for example `DP1_DP_SEC_CNTL2__DP_SEC_GSP4_SEND__SHIFT` or `DIG1_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH_MASK`.

Major visible groups are:

- Tail of `DP0` link/stream support: AUX-less ALPM control and interrupt status, stream and link symbol counters, panel replay tunneling optimization, and DPHY fast-training control/status.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`: `VPG1` generic packet indexed data access, frame-update and immediate-update controls for generic packets 0-14, pending status bits, VPG memory power controls, and ISRC1/ISRC2 indexed data.
- `dce_dc_dio_dig1_apg_apg_dispdec`: `APG1` audio packet generator reset/enable state, debug packet/audio info fields, IEC 60958 channel-status debug words, audio CRC controls/results, debug ramp generation, audio FIFO/output status, debug audio DTO controls, memory power, and spare bits.
- `dce_dc_dio_dig1_dme_dme_dispdec`: `DME1` metadata engine control and memory power control. Fields include requestor ID, engine enable, stream type, double-buffer pending/taken flags, taken/missed clear bits, DB disable, and transmission-missed status.
- `dce_dc_dio_dig1_dispdec`: `DIG1` front-end and back-end stream-encoder fields. This includes source selection, FE clock/reset/gating, FE enable, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, HDMI status, HDMI GC, HDMI double-buffer control, ACR N/CTS programming and readback, audio control, BE clock/control/enable, TMDS control characters and sync/DC-balance generation, and the DIG version register.
- `dce_dc_dio_dp1_dispdec`: most of the `DP1` stream/link encoder field layout. This covers link status, pixel format, MSA colorimetry/misc/timing values, stream control, steer FIFO, DPHY controls and training/test/CRC state, TU control, pixel-format double-buffering, secondary data packet controls, audio N/M/timestamp fields, MSE/MST slot allocation tables and status, HBLANK/MSO controls, GSP secondary packet send controls, DP double-buffer controls, metadata transmission, ALPM and AUX-less ALPM, GSP8-GSP11 enable/DB status, symbol counters, panel replay tunneling optimization, and fast-training control/status.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`: `VPG2` generic packet, frame-update, immediate-update, status, memory power, and ISRC data fields. This mirrors the `VPG1` layout in this chunk.
- `dce_dc_dio_dig2_apg_apg_dispdec`: `APG2` audio packet generator fields mirroring `APG1`, including reset/enable, debug generation, packet/audio debug payloads, 60958 channel status, audio CRC, ramp, status, DTO, memory power, and spare fields.
- `dce_dc_dio_dig2_dme_dme_dispdec`: `DME2` metadata engine and memory power fields mirroring `DME1`.
- Start of `dce_dc_dio_dig2_dispdec`: `DIG2` FE source/clock/enable, output CRC, clock pattern, and the beginning of test pattern fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor symbol substitution after the header is included.

The implied runtime control flow lives in downstream display code. Driver code chooses a logical block instance, uses register-list macros to map generic names such as `DP_SEC_CNTL2`, `HDMI_GENERIC_PACKET_CONTROL0`, `DME_CONTROL`, or `VPG_GSP_FRAME_UPDATE_CTRL` to concrete instance-prefixed registers, and then uses these masks/shifts through helpers such as `REG_UPDATE`, `REG_SET`, and `REG_GET`.

Several visible register groups imply ordered hardware interactions that this header cannot enforce:

- Indexed VPG packet access requires programming `VPG_GENERIC_DATA_INDEX` before using the byte-wide data fields.
- VPG frame/immediate update controls have corresponding pending bits; software normally sets update bits and may poll or observe pending state.
- DME metadata control has double-buffer pending/taken/missed flags and clear bits; correct sequencing depends on the metadata programming path.
- HDMI generic packet and DP secondary packet controls split send/continuous/line controls across many packed registers, with pending/status bits in adjacent fields.
- DP MSE/MST slot allocation uses `DP_MSE_SAT0` through `DP_MSE_SAT2` plus `DP_MSE_SAT_UPDATE`; consumers must program slot/source fields and then trigger/update as a unit.
- ALPM, AUX-less ALPM, panel replay, and fast-training fields interact with link training and vertical-blank timing; the masks expose bit positions but not timing rules.
- APG audio CRC and FIFO status fields include done/status/clear bits whose read/write side effects are only known from hardware metadata or consumer code.

## State and Data Model

This chunk models hardware state as immutable bit-layout constants. The software-owned data model is external; here, each macro describes a field position and width inside a 32-bit register.

Important state domains visible in the chunk include:

- DisplayPort link and video stream state: link training complete/status, embedded-panel mode, pixel encoding/component depth/dynamic range, MSA values, VBID, stream enable/blanking/status, steer FIFO selection, DPHY lane/symbol controls, training patterns, 8b/10b and scrambling controls, DPHY CRC, transfer-unit parameters, HBLANK, MSO mode/counts, and stream/link symbol counters.
- DisplayPort secondary packet state: `DP_SEC_CNTL`, `DP_SEC_CNTL1`, and `DP_SEC_CNTL2` through `DP_SEC_CNTL7` expose audio, timestamp, metadata, GSP, and PPS send/continue/pending style fields. These include fields for GSP4-GSP14, GSP8-GSP11 DB status, metadata transmission line references, and ALPM-related packet controls.
- MST/MSE state: slot allocation table fields encode stream source and slot counts for multiple allocation entries, update triggers, link timing, misc control, and status readback for the same allocation table entries.
- Low-power and replay state: ALPM and AUX-less ALPM fields encode sleep pattern/line timing, FEC wake timing, hardware-mode enable/status/current state, frame number, interrupt mask/occurred/status/clear, and wakeup frame/line reporting. Panel replay tunneling optimization exposes enable, double-buffer enable, and pending bits.
- VPG generic-packet state: each VPG instance exposes indexed generic data bytes, frame-update and immediate-update request bits for generic packets 0-14, pending bits for the same slots, generic double-buffer pending/current status, memory power state, and indexed ISRC1/2 data bytes.
- APG audio state: reset/done, APG enable and DP stream ID, ASP channel-count override, debug generation payload controls, ACP/audio-info debug fields, IEC 60958 channel status words, audio CRC enable/count/channel/result/done/clear, debug ramp min/max/inc/dec data, audio output/fifo overflow status, debug DTO base/multiplier/divider, output-active status, and APG memory power state.
- DME metadata state: metadata engine enable, requestor ID, stream type, DB pending/taken/taken clear, DB disable, transmission missed/missed clear, and DME memory power state.
- DIG/HDMI/TMDS state: FE/BE source, clock/reset/gating and enable bits; output CRC setup/result; test pattern and random pattern state; FIFO watermarks/limits and stereo field handling; HDMI keepout, scrambling, deep color, audio/ACR/VBI/infoframe/generic-packet controls; ACR N/CTS programmed and readback fields; TMDS control characters, sync patterns, DC balancer, and generated control bits.

The repeated `DIG1`/`VPG1`/`APG1`/`DME1` and `DIG2`/`VPG2`/`APG2`/`DME2` groups are instance-specific copies. They expose similar field layouts with different register prefixes; callers must select the correct physical instance rather than treating same-shaped macros as interchangeable.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, supplies register addresses and base indices for these same symbolic register names.
- DCN 4.2 resource/register-list code maps generic driver-facing register names to instance-prefixed hardware symbols. Visible consumers in this tree include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.h`, which lists DIG HDMI generic packet controls, DP secondary controls, DME controls, and VPG controls.
- DIO stream encoder headers and implementations consume these field names through `SE_SF(...)` and register helper macros. Related patterns are visible in `dcn42_dio_stream_encoder.h` for HDMI color fields and in older DCN stream encoder headers for DP secondary/GSP, HDMI generic packet, and DME metadata fields.
- VPG code uses `VPG_GSP_FRAME_UPDATE_CTRL` fields to request per-generic-packet frame updates.
- Link encoder code uses `DP_MSE_SAT*` and `DP_MSE_SAT_UPDATE` fields for MST slot allocation programming.
- APG/DME/VPG/DIG semantics depend on DCN 4.2 hardware register metadata. This header does not include reset values, access permissions, legal enum values, timing restrictions, or write-one-to-clear annotations.

## Risks and Invariants

- A wrong shift or mask compiles cleanly but can cause MMIO helpers to write or read the wrong hardware bits. Risk is highest for reset/enable, clock-gating, metadata, packet-send, MST slot allocation, ALPM, interrupt-clear, and memory-power fields.
- Shift/mask pairing is the main structural invariant, but chunk boundaries break it. The start relies on prior `DP0` definitions, and the final `DIG2_DIG_TEST_PATTERN` register is incomplete in this chunk.
- Repeated instance blocks are easy to confuse. `DIG1_*` and `DIG2_*`, `DP0_*` and `DP1_*`, or `VPG1_*` and `VPG2_*` fields can have identical bit layouts but target different hardware blocks.
- Pending/status/clear fields are not distinguishable from ordinary writable controls by macro form. Consumers must know which bits are read-only, write-one-to-clear, self-clearing, latched, or double-buffered.
- Indexed data registers are under-specified in this header. For VPG generic packet and ISRC data, the index/data coupling is encoded only by names and comments.
- Several fields encode compact protocol values rather than literal units: DP pixel format, MSA misc/colorimetry, audio sample/channel status, HDMI deep-color depth, ACR values, MSE slot counts, ALPM line/frame numbers, and fast-training timing values.
- Large packed control registers for HDMI generic packets and DP secondary packets contain many adjacent one-bit fields. Automated edits or copy/paste changes risk cross-packet off-by-one errors.
- Memory power fields in VPG/APG/DME blocks expose force/disable/state/default-low-power controls; incorrect programming could affect block availability or power-management behavior outside the local encoder path.

## Unresolved Cross-Chunk References

- The `DP0` address block begins before line 40215. Full `DP0` coverage requires the previous chunk for link controls, MSA, secondary packet controls, MSE/MSO, and initial ALPM fields.
- The `DIG2_DIG_TEST_PATTERN` definition is cut off at line 42634. Its remaining masks, subsequent `DIG2` FIFO/HDMI/TMDS fields, and the corresponding `DP2` block are expected in later chunks.
- Whole-file instance symmetry cannot be established from this chunk alone. `DIG0`/`DP0` earlier fields and later `DIG3`/`DIG4` or `DP2+` blocks must be merged to determine all supported DIO instances.
- Register offsets and base indices are outside this file and must be resolved from the companion offset header chunks.
- Runtime users and exact access rules are outside this generated header. The merged report should connect these macros to DCN 4.2 stream encoder, link encoder, VPG, APG, DME, resource, and power-management code paths.
- Hardware reset values, enum meanings, write-clear behavior, and timing constraints remain unresolved without the ASIC register specification or generator metadata.

# Chunk Research: chunk_265ae6b6ca2f_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 54619-57464

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks, using the generated naming pattern:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range contains 2,035 visible `#define` lines across 341 register macro groups. It starts in the middle of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`, continues through Azalia/HDA root and stream descriptor fields, many display debug-indirect blocks, Azalia codec/pin fields, and ends in the middle of `AUDIO_DESCRIPTOR11`.

There are no functions, structs, enums, or executable statements in this chunk.

## APIs And Data Defined

- The public API surface is the set of generated bitfield macros consumed by AMDGPU display code and register-table macros.
- Each register field generally appears as a pair: one `__SHIFT` constant giving the bit position and one `_MASK` constant giving the field mask.
- Full-width data registers use masks such as `0xFFFFFFFFL`; narrow fields use explicit packed masks such as `0x0000000FL`, `0x0000FF00L`, or `0xFF000000L`.
- This header supplies field layout only. Register offsets and base indexes are defined in the matching DCN 4.1.0 offset header, not here.

Major visible macro families:

- Azalia/HDA endpoint/root immediate command fields:
  - Completion of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_*`.
  - `AZROOT1_AZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA` and `..._INDEX`.
- HDA output stream descriptor fields for streams 0 through 7:
  - `AZSTREAM{0..7}_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` includes `STREAM_RESET`, `STREAM_RUN`, interrupt enables, `STRIPE_CONTROL`, `TRAFFIC_PRIORITY`, `STREAM_NUMBER`, completion/error status bits, and `FIFO_READY`.
  - Per-stream buffer and format registers define link position, cyclic buffer length, last valid index, FIFO size, audio format fields, BDL lower/upper base address fields, and link-position alias fields.
- Empty address-block markers:
  - Several HDCP, DIO, HUBP/HUBBUB, DP/DIG/AUX/HPD, encoder, power, and debug address blocks are present only as comments in this slice and have no visible field definitions.
- Color/format/debug conversion blocks:
  - `cnvc_cfg_cnvc_cfgdebugind` defines CNVC flow-control signals, dynamic clock status, ready/startup bits, request/ready handshakes, and register-to-floating-point conversion input/output snapshots.
  - `cm_cmdebugind` defines color-management flow-control, bypass/status fields, CSC/bias conversion snapshots, and mode/status bits.
- Writeback debug:
  - `mcif_wb0_mcif_wbdebugind` defines `ID01` through `ID12` writeback formatter, manager, arbiter, and P010 debug snapshots as full-width values.
- MPC/MPCC debug:
  - `mpc_ocsc_mpc_ocscdebugind` defines output CSC mode and coefficient-format debug fields for MPC outputs 0 through 3.
  - `mpcc0_mpccdebugind` through `mpcc3_mpccdebugind` repeat the same field layout for MPCC instances 0 through 3: source selection, top/bottom gains, background color components, control and stereomode control, top/bottom/OPP pixel samples, recout and MPC dimensions, and sideband state.
  - `mpcc_ogam{0..3}_mpcc_ogamdebugind` defines output-gamma control fields.
  - `mpcc_mcm{0..3}_mpcc_mcmdebugind` defines MCM/3D LUT and gamut remap debug fields.
- OTG debug:
  - `otg0_otgdebugind` through `otg3_otgdebugind` repeat `OTG_DBG_DATA1` through `OTG_DBG_DATA10`, scaler-interface status, DOUT data/blank/CRC RGB sample fields, and DOUT timing/control signal fields.
- Azalia codec and pin-control fields:
  - `azendpoint_f2codecind` defines converter format, channel/stream ID, digital converter flags, stripe/ramp controls, converter widget capabilities, supported sample rates and bit depths, stream formats, pin connection list and widget control, unsolicited response, pin sense, configuration defaults, speaker/channel allocation, downmix, ACP packet indexing/data, audio descriptors, multichannel enable fields, lipsync, HBR, sink-info indexing/data, multichannel mode, channel status override registers, association/status fields, LPIB snapshot fields, coding type, format-change reporting, wireless-display identification, remote keepalive, pin widget capabilities, pin capabilities, and connection-list length.
- Audio descriptor indirect fields:
  - `azendpoint_descriptorind` defines `AUDIO_DESCRIPTOR0` through visible beginning of `AUDIO_DESCRIPTOR11`, using the repeated fields `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and `SUPPORTED_FREQUENCIES_STEREO`.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time constants used by register helper code.

Typical consuming flow:

1. A DCN 4.1.0 implementation includes this shift/mask header together with the matching offset header.
2. Register-table macros paste symbolic register and field names into generated macro names.
3. Write/update helpers shift a field value by `__SHIFT`, mask with `_MASK`, and merge the result into a register value.
4. Read helpers apply `_MASK` and shift back by `__SHIFT` to decode hardware state.

The chunk indirectly affects runtime behavior because incorrect shift/mask values would cause consumers to read or write the wrong bits inside valid MMIO registers.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants describe hardware register state layouts for HDA/Azalia audio stream descriptors, audio codec/pin controls, display color-management debug state, MPCC composition/debug state, OTG debug state, and writeback debug state.
- State affected by consumers includes stream reset/run and interrupt control, audio BDL pointer programming, audio sample format programming, codec capability reporting, pin/sink metadata, multichannel/HBR/lipsync behavior, color pipeline debug snapshots, MPCC blend/sideband status, OTG timing/data debug output, and writeback debug readout.
- Several groups are repeated per instance. For example `AZSTREAM0_1` through `AZSTREAM7_1`, `MPCC0` through `MPCC3`, `MPCC_OGAM0` through `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, and `OTG0` through `OTG3` must remain instance-consistent.
- Some fields intentionally share the same bit position and mask under different names, such as `STREAM_TYPE` and `STREAM_TYPE_R` in `AZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

## Dependencies

- This file depends on generated register naming consistency with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk provides field layouts but not register addresses.
- Consumers depend on AMD display register access/update helpers and generated register-list macros that paste register and field tokens into these names.
- The HDA/Azalia field names match HD Audio concepts such as stream descriptors, buffer descriptor lists, converter widgets, pin widgets, unsolicited responses, ELD/audio descriptors, and link-position-in-buffer snapshots.
- The display debug fields depend on the broader DCN pipeline model: CNVC, CM, MCIF writeback, MPC/MPCC, OGAM/MCM, and OTG debug paths.
- Empty address-block comments imply corresponding offset/register blocks may exist in the offset header or adjacent chunks even though no shift/mask fields are visible here.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt register programming or debug decoding.
- Macro names are part of the API. Token-pasting consumers require exact register, field, suffix, and instance naming.
- Shift/mask pairs must remain paired. Boundary-local checks must account for this chunk starting and ending inside macro groups.
- Instance-repeated groups must remain structurally identical where the generated hardware model intends repetition. Copying `MPCC0` masks into an `MPCC1` name with a missed instance token would compile but target the wrong generated symbol.
- Full-width debug/data fields with `0xFFFFFFFFL` masks are intentional and should not be narrowed without hardware-register proof.
- Empty address-block markers are not dead code by themselves; they preserve generated block ordering and may matter for comparing this file against the register database or offset header.
- This file is generated-style register metadata. Manual reformatting, renaming, or deduplication is high risk because downstream code often references these names through macros rather than direct textual search.

## Unresolved Cross-Chunk References

- The first visible line is only the mask half of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`; its `__SHIFT` macro is immediately before this chunk.
- The surrounding `dcn_dcec_hda_azinputendpoint_azdec` address block begins before this range, so its full local context is outside this chunk.
- The chunk ends after the first two `AUDIO_DESCRIPTOR11` shift macros. The remaining `AUDIO_DESCRIPTOR11` shift/mask definitions, later audio descriptors, the following sink-info block, and the closing region of the header are outside this range.
- Offset definitions for every register named here are outside this chunk in the matching offset header.
- Runtime consumers that program or decode these fields are outside this header; this chunk alone cannot prove which fields are read-only, write-only, sticky, write-one-to-clear, or latched.

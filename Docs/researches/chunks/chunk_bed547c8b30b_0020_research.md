# Chunk Research: chunk_bed547c8b30b_0020

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 47087-49653

## Scope

This chunk is a generated-style AMD DCN 3.2.1 shift/mask header slice. It contains only C preprocessor register-field constants: `#define` entries for `__SHIFT` values and matching `_MASK` values. It does not define executable C, structs, enums, inline helpers, function-like macros, or storage.

The range starts inside the mask half of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, then covers the tail of the HPO DP Sym32 encoder instance 3, HPO DP link/DPHY instances 0 and 1, HDA/Azalia controller and endpoint register field layouts, legacy VGA indexed registers, and the beginning of F2 codec input endpoint fields. It ends inside `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`.

## APIs and Register Surfaces

The API exported by this chunk is a macro namespace used by AMDGPU/DCN code to compose and decode hardware register fields. The visible naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro groups visible in this line range:

- `DP_SYM32_ENC3_*` fields for GSP sideband packet control registers 8-14, SDP stream/audio/metadata controls, video MSA/VBID/stream/panel replay/CRC controls, memory power, and spare bits. The opening lines also include the final masks for `GSP_CONTROL7` from the preceding chunk.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*` link encoder clock and spare fields, each grouped under separate HPO DP link encoder address blocks.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*` DPHY Sym32 fields for control/status, SAT update, per-VC rate counters, per-VC SAT counters/status, training-pattern configuration, PRBS seeds, square pulse/custom TP data, error status, symbol override, CRC config/status/count, and related test/control fields.
- HDA controller fields for CORB/RIRB command rings, immediate command/response interfaces, DMA position buffers, wall clock aliasing, stream descriptor controls, and output stream descriptor data for `AZSTREAM0` through `AZSTREAM7`.
- HDA endpoint/root/input endpoint immediate command data/index fields, separate from the controller stream descriptors.
- Legacy VGA indexed register fields for sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00` through selected `CRT22`), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14`).
- `AZALIA_F2_CODEC_*` output converter and pin control fields covering converter format, stream/channel IDs, digital converter flags, stripe/ramp/GTC embedding controls, audio widget capability parameters, supported rates/formats, connection list entries, pin sense, default configuration, channel allocation, audio descriptors, multichannel enables, lipsync, HBR, codec status overrides, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and pin capability parameters.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` descriptor-index fields for sample rates, channel count, bit depth, formats, reserved bytes, maximum bit rate, and descriptor enable state.
- Sink info fields for manufacturer/product IDs, sink description length, two port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte slots.
- Azalia CRC result fields for input CRC0/CRC1 channel 0-7 and output/controller CRC0/CRC1 channel 0-7.
- Initial `AZALIA_F2_CODEC_INPUT_*` converter and input pin-control fields, including converter format, channel/stream ID, digital converter flags, input widget capabilities, supported size/rates, stream formats, input pin sense/default configuration, channel allocation, even-numbered multichannel enables, HBR, and the start of odd-numbered multichannel enables.

Visible address block comments identify these hardware blocks:

- `dce_dc_hpo_dp_link_enc0_dispdec`
- `dce_dc_hpo_dp_dphy_sym320_dispdec`
- `dce_dc_hpo_dp_link_enc1_dispdec`
- `dce_dc_hpo_dp_dphy_sym321_dispdec`
- `dce_dc_hda_azcontroller_azdec`
- `dce_dc_hda_azendpoint_azdec`
- `dce_dc_hda_azinputendpoint_azdec`
- `dce_dc_hda_azroot_azdec`
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec`
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`
- `azendpoint_f2codecind`, `azendpoint_descriptorind`, and `azendpoint_sinkinfoind`
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`
- `azinputendpoint_f2codecind`

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: comments name a register or address block, followed by its generated field shift constants and mask constants.

The implied consumer flow is external:

1. DCN/AMDGPU code includes this header alongside companion register offset/default headers.
2. A register helper or table initializer selects a register and field by macro name.
3. The field value is shifted with the `__SHIFT` macro and constrained with the `_MASK` macro, or a raw register value is decoded with the same pair.
4. Any runtime behavior, such as acknowledging an interrupt, programming an audio stream descriptor, selecting a VGA indexed register, or enabling HBR/multichannel audio, happens in the downstream register read/modify/write call, not in this header.

The chunk has strong repetition across hardware instances: DPHY instance 0 and 1 share the same field shapes with different macro prefixes, output streams 0-7 repeat the same descriptor layout, CRC channel groups repeat channel 0-7, and audio descriptor/sink description indexed registers repeat byte or descriptor fields.

## State Model

This header describes hardware state layout rather than software-owned state.

- `DP_SYM32_ENC3_*` fields model HPO DisplayPort Sym32 encoder sideband packet transmission state, audio SDP generation, metadata packet behavior, video stream controls, panel replay status/control bits, CRC enable/status/result fields, and memory power settings.
- `DP_LINK_ENC*` and `DP_DPHY_SYM32*` fields model high-performance DP link encoder and DPHY state: active/ready status, scheduling update bits, virtual-channel rate/SAT counters, link training pattern generation, custom symbol/test pattern data, error detection counters/status, symbol override controls, and CRC capture.
- HDA controller and stream descriptor fields model CORB/RIRB ring pointers and controls, immediate command/response transaction state, DMA position buffer base addresses, stream run/reset/interrupt/FIFO/status bits, stream format, buffer length, last valid index, FIFO size, BDL pointers, and link-position aliases.
- VGA groups model legacy indexed register state for sequencer, CRT controller, graphics controller, and attribute controller fields. These macros represent field extraction/programming for legacy display compatibility paths, not modern DCN pipe state.
- F2 codec output endpoint fields model HDMI/DP audio converter state, digital converter flags, pin widget configuration, default ELD/connection-related values, speaker/channel allocation, audio descriptor data, HBR capability/enables, multichannel enable/mute/channel IDs, LPIB snapshot state, coding/format status, wireless-display identification, remote keepalive, and codec pin/widget capability parameters.
- Audio descriptor and sink-info indexed registers model ELD-like sink capability data: supported rates, channel count, bit depth, format code, maximum bit rate, manufacturer/product/port identity, and sink description bytes.
- CRC result groups expose per-channel 32-bit CRC result registers for input and output/controller audio paths.
- The input endpoint tail models an input converter and input pin-control path that mirrors parts of the output endpoint shape but with input-specific enable/sense/multichannel fields.

## Dependencies

Direct dependencies are preprocessor-level and naming-contract based:

- Runtime users need companion DCN 3.2.1 register address headers, typically generated `*_offset.h` files, because this chunk contains field positions and masks but no register addresses.
- The macro naming convention must remain synchronized with AMD register helper macros and generated register tables that refer to symbols by exact names or by token concatenation.
- Field semantics depend on AMD DCN 3.2.1 hardware documentation and the generated register database that produced this header. The shift/mask file alone cannot identify reset values, write-one-to-clear behavior, access type, clock domain, or side effects.
- The HDA/Azalia sections depend conceptually on HD Audio controller and codec register semantics: CORB/RIRB, stream descriptors, converter formats, pin controls, ELD/sink info, and CRC result behavior.
- The HPO DP sections depend conceptually on DisplayPort link encoder/DPHY/sideband packet programming code elsewhere in the AMDGPU display stack.
- The VGA sections depend on legacy indexed VGA access conventions and the surrounding AMD display code that maps these fields to actual indexed I/O or MMIO windows.

## Risks and Edge Cases

- The chunk opens mid-register: `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` has only its final mask definitions visible here; its register comment and shift definitions are in the previous chunk.
- The chunk ends mid-register: `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` has only its first visible lines in this chunk, and later fields or masks continue after line 49653.
- Long generated macro names are brittle. A one-character typo can break token-concatenating register helpers even if the numeric value looks reasonable.
- Many groups are highly repetitive across instances and channels. Copy/paste or generator alignment errors would be easy to miss in review, especially for `DP_DPHY_SYM320` versus `DP_DPHY_SYM321`, `AZSTREAM0` through `AZSTREAM7`, and audio descriptor/sink description indexes.
- Some masks cover full 32-bit registers, such as CRC channels, LPIB snapshots, stream-format bitmaps, audio descriptor data, and sink-description data. Consumers must know whether these are data payloads, status snapshots, or control words from external documentation.
- Address and pointer fields are split into lower/upper base-address registers for RIRB, DMA position, stream BDL, and related HDA buffers. Downstream code must combine/program them according to the hardware address-width rules.
- Several fields look status-like or side-effectful when written through downstream helpers, including CORB/RIRB reset/error/interrupt fields, stream descriptor status/interrupt bits, immediate command status, DPHY error/CRC status, pin sense, format changed, remote keepalive, and snapshot locks.
- Legacy VGA indexed register fields may have access sequencing requirements outside this header; these macros do not capture index/data port ordering or latch behavior.
- Numeric fields such as sample base divisor/multiple/rate, bits per sample, channel counts, VC rates, SAT counters, stream IDs, and channel IDs are only bit layouts here. Valid value ranges and reserved encodings are not expressed beyond the masks.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` definition and likely for earlier `GSP_CONTROL*` registers in the same sequence.
- Follow-on chunks are needed for the rest of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, odd-numbered input multichannel registers, input endpoint LPIB/status fields, and any remaining Azalia input endpoint definitions.
- Register addresses, reset values, access permissions, and generated instance tables are outside this `*_sh_mask.h` chunk and must be resolved from companion generated AMD DCN headers.
- Runtime programming flows for DP sideband packet generation, DPHY link training/CRC/error handling, HDA stream setup, CORB/RIRB command processing, ELD/sink-info publication, and VGA indexed access live in AMDGPU/DCN source files outside this header.
- Whether any status or interrupt fields are read-only, write-one-to-clear, write-one-to-set, sticky, or double-buffered cannot be determined from this shift/mask-only slice.

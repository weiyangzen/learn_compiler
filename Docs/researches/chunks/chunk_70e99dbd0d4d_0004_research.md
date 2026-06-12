# Chunk Research: chunk_70e99dbd0d4d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 7890-10359

## Scope and Role

This chunk is a generated-style section of the DCN 4.2.0 shift/mask register header. It contains C preprocessor constants only: no functions, structs, enums, include directives, conditionals, or executable control flow.

The visible range has 2,002 `#define` entries. Each macro exposes either a bit-field shift (`__SHIFT`) or a bit-field mask (`_MASK`) for a hardware register field. These symbols are consumed by AMDGPU/DC display code together with matching register offset macros from sibling offset headers.

The chunk starts mid-register at line 7890 with `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION__CHANNEL_ALLOCATION_MASK`. The corresponding `CHANNEL_ALLOCATION__SHIFT` and the address-block context for input endpoint 1 are immediately before this range. The chunk ends mid-register at line 10359 inside `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`; the remaining fields for that stream descriptor continue after this range.

## Visible API Surface

The API surface is a large set of macro names whose naming convention encodes:

- hardware block or instance, such as `AZF0INPUTENDPOINT2`, `DPIA_PORT_AUX5`, or `AZSTREAM0_0`
- register name, such as `AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
- field name, such as `DIGEN`, `SUPPORTED_FREQUENCIES`, or `STREAM_RUN`
- either a shift value or a bit mask

Major visible groups are:

- Tail of `AZF0INPUTENDPOINT1` input-pin control fields: hot-plug control, unsolicited response force, default configuration response, LPIB snapshot/timer, input status, and audio infoframe fields.
- Full repeated `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7` address blocks. Each endpoint defines input converter and input pin fields for audio widget capabilities, converter format, channel/stream IDs, digital converter status/control, supported stream formats and rates, pin capabilities, unsolicited responses, pin sense, widget control, multichannel enable maps, HBR response, channel allocation, hot-plug control, configuration defaults, LPIB snapshot state, input activity/status, and infoframe decoding.
- `dscc_dsccdebugind0`, `dscc_dscc_dispclk_debugind0`, `dsccif_dsccifdebugind`, and `dsc_top_dsc_topdebugind` debug blocks. These provide selector, enable, and data masks for DSCC, DSCC display-clock, DSCCIF, and DSC top debug buses.
- `dpia_port0` through `dpia_port5` debug blocks with debug ID and debug bus fields.
- `dpia_port_ml0` through `dpia_port_ml5` multi-lane debug blocks. Each has a test debug ID and seven debug-data registers.
- `dpia_port_aux0` through `dpia_port_aux5` AUX debug blocks. Each has a test debug ID and seven AUX test debug registers.
- `dpia_mu0_dpia_mu_debugind`, with a `DPIA_MU_DEBUG_ID` selector field.
- `azendpoint_descriptorind`, defining `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes max channels, supported frequencies, descriptor byte 2, and stereo-frequency support fields.
- HDA/Azalia decoder command blocks: `AZENDPOINT0`, `AZINPUTENDPOINT0`, and `AZROOT0` immediate command data/index fields.
- Start of output stream descriptor blocks: complete `AZSTREAM0_0` stream descriptor fields through link-position alias, and the first fields of `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The header provides symbolic constants that become immediate values during preprocessing and compilation.

Effective control flow occurs in consumers that combine these masks and shifts with MMIO register offsets. Typical call-site behavior would read a register, isolate fields with `_MASK`, shift field values with `__SHIFT`, and write modified values back through AMDGPU display register access helpers. Ordering-sensitive behavior, such as programming stream descriptors, forcing unsolicited responses, reading LPIB snapshots, or selecting a debug bus ID before sampling debug data, is not represented in this header.

## State and Data Model

This chunk describes hardware register bit layout, not software-owned mutable state.

Important state domains visible in the macros include:

- HDA/Azalia input endpoint audio state: converter format, number of channels, sample rate encoding, bits per sample, stream type, stream/channel IDs, digital converter flags, stream format capability masks, supported size/rate capability fields, pin capabilities, widget control, HBR enable/capability, channel allocation, hot-plug audio enable, unsolicited response payload/force, default configuration response fields, LPIB position snapshots, cyclic buffer wrap count, input activity, channel layout, and infoframe validity.
- Multichannel routing state for input endpoints 2-7: two enable registers per endpoint map multichannel slots 0-7 to enable, mute, and channel-ID fields.
- Debug selector/data state for DSCC, DSCC display clock, DSCCIF, DSC top, DPIA per-port debug buses, DPIA multi-lane debug buses, AUX debug buses, and the DPIA MU debug selector.
- Audio descriptor state for up to 14 descriptors: max channel count, supported frequency bitmap, descriptor byte 2, and stereo frequency bitmap.
- HDA immediate command interface state: 32-bit command data payloads and 17-bit command index payloads for endpoint, input endpoint, and root command paths.
- Output stream descriptor state for stream 0: run/reset bits, interrupt enables, stripe/priority/stream-number fields, completion/error/FIFO status flags, link position, cyclic buffer length, last valid index, FIFO size, audio stream format, buffer descriptor list lower/upper base address, and link-position alias.
- Partial output stream descriptor state for stream 1: the chunk includes only the first shift fields for reset, run, interrupt enables, stripe control, traffic priority, and stream number.

The masks encode field widths and positions, but they do not encode access permissions, reset values, write-one-to-clear behavior, read side effects, timing constraints, or legal value ranges beyond bit width.

## Dependencies

- This chunk depends only on the C preprocessor at the file level.
- It is semantically paired with DCN 4.2.0 register offset headers, especially matching `dcn_4_2_0_offset.h` symbols, because shifts/masks need register addresses to be useful.
- Runtime use depends on AMDGPU/DC register access helpers and generated register tables that map logical display/audio/DPIA objects to these hardware symbols.
- Hardware interpretation depends on the DCN 4.2.0 register specification and HDA/Azalia, DisplayPort/DPIA, DSC, and audio descriptor conventions.
- The repeated endpoint and port-instance blocks depend on caller-side instance selection. The header does not validate whether endpoint 2-7, port 0-5, AUX 0-5, or stream 0-1 is the intended physical block.

## Risks and Invariants

- Manual edits are high risk. A wrong mask or shift compiles cleanly but causes consumers to read, clear, or set the wrong hardware bits.
- Shift/mask pairs are the core invariant. For most visible fields, a `__SHIFT` macro and a matching `_MASK` macro appear together. The range boundaries intentionally break that invariant for the first line and the final `AZSTREAM1_0` register.
- The input endpoint blocks are nearly identical across endpoints 2-7. Copying a macro from the wrong endpoint would target the wrong audio input path while preserving a plausible field name and bit layout.
- Debug blocks often have selector/data coupling. Code must program the appropriate `*_DEBUG_ID` or test debug ID before interpreting `*_DEBUG_*` data fields; this relationship is implied by names but not enforced by the macros.
- Several fields represent status or latched hardware state, such as input activity, FIFO ready, FIFO/descriptor error, buffer completion interrupt status, LPIB snapshots, and pin sense. The header cannot distinguish read-only status from writeable control bits.
- Buffer descriptor list base-address fields include unimplemented lower bits and implemented address bits. Consumers must preserve alignment and avoid treating the full lower-base register as an arbitrary 32-bit address field.
- Audio format fields are compact encodings, not literal sample rates or channel counts. Consumers need the HDA format encoding rules when composing values from `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, and `SAMPLE_BASE_RATE`.

## Unresolved Cross-Chunk References

- The chunk begins after the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION__CHANNEL_ALLOCATION__SHIFT` macro and after earlier input endpoint 1 fields. Full endpoint 1 coverage is in the previous chunk.
- The repeated `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7` masks likely mirror address and offset definitions in sibling offset chunks. This chunk alone cannot map these fields to MMIO addresses.
- `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` is cut off at line 10359. Its remaining shifts, masks, and subsequent stream 1 descriptor registers are in the next chunk.
- Runtime users that program these fields are outside this source range. The chunk does not reveal which driver paths configure input endpoints, DPIA debug selectors, audio descriptors, or output stream descriptors.
- Field access rules, reset values, and side-effect semantics require the hardware register specification or generated metadata not present in this chunk.

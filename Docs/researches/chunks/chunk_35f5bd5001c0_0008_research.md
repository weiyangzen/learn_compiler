# Chunk Research: chunk_35f5bd5001c0_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 17825-18209

## Scope

This chunk is the final slice of the generated DCE 12.0 register-offset header. It contains preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements. The slice starts inside the `azf0inputendpoint4_inputendpointind` block, covers the complete `azf0inputendpoint5`, `azf0inputendpoint6`, `azf0inputendpoint7`, `f2codecind`, audio descriptor/sink/CRC, and legacy VGA indirect blocks, then closes the file-level include guard with `#endif`.

The visible constants are `ix*` indirect-register offsets. They name register indices within address blocks whose visible comments all report base address `0x0`; the actual hardware access path is supplied by consumers of this header and by neighboring register accessor infrastructure outside this chunk.

## APIs And Constants Defined

The chunk defines 326 `#define` constants. These macros are the exported interface of this slice because downstream AMDGPU/DCE code includes this header and uses the names as compile-time register indices.

Visible groups include:

- The tail of `AZF0INPUTENDPOINT4`, starting at `ixAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER` and continuing through input-pin status/infoframe offsets.
- Complete `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` groups, each repeating the same converter and input-pin offset pattern: converter widget capabilities, converter format, stream ID, digital converter, supported formats/rates, pin capabilities, unsolicited response, pin sense, widget control, multichannel controls, HBR, channel allocation, hot-plug control, LPIB snapshot/LPIB/timer, input status, and infoframe.
- The `AZALIA_F2_CODEC_*` function-2 codec block, including root/function parameters, converter controls, pin controls, audio descriptors, multichannel enables, channel-status overrides, LPIB/status fields, input converter/pin controls, and input-pin channel-status registers.
- `ixAUDIO_DESCRIPTOR0` through `ixAUDIO_DESCRIPTOR13` for indexed audio descriptor entries.
- Sink-info registers such as manufacturer/product IDs, sink description length, port IDs, and `ixSINK_DESCRIPTION0` through `ixSINK_DESCRIPTION17`.
- Input and output CRC result registers for channels 0-7: `ixAZALIA_INPUT_CRC0_*`, `ixAZALIA_INPUT_CRC1_*`, `ixAZALIA_CRC0_*`, and `ixAZALIA_CRC1_*`.
- Legacy VGA indexed register names for sequencer (`ixSEQ00`-`ixSEQ04`), CRT controller (`ixCRT00`-`ixCRT18`, plus `ixCRT1E`, `ixCRT1F`, `ixCRT22`), graphics controller (`ixGRA00`-`ixGRA08`), and attribute controller (`ixATTR00`-`ixATTR14`).

One intentional alias is visible in the F2 codec pin block: `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`. This likely exposes the same indexed data register under both a logical descriptor name and a data-register name.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control-flow event is the closing `#endif` for `_dce_12_0_OFFSET_HEADER`, whose opening guard is at the beginning of the file outside this chunk.

Runtime control flow is indirect: C files that include this header pass these constants into AMD register read/write helper paths. The choice of which macro to use is made in those consumers; this range only supplies numeric register indices.

## State And Data Effects

The chunk mutates no runtime state. Its compile-time state effect is to populate the preprocessor namespace with DCE 12.0 register-offset names.

Because these are raw hardware register offsets, changing any value changes the address/index that later register accessors use. That can affect HDMI/DisplayPort audio configuration, input endpoint status reads, audio descriptor programming, CRC diagnostics, or legacy VGA register access depending on the consumer path.

The values are plain hexadecimal integer literals with no type suffixes. They rely on C integer constant semantics and are intended for use as small register index constants, not as storage-backed data.

## Dependencies

This chunk depends on file context before the requested range for:

- The copyright/license block.
- The include guard declaration, `#ifndef _dce_12_0_OFFSET_HEADER` and `#define _dce_12_0_OFFSET_HEADER`.
- The start of the `azf0inputendpoint4_inputendpointind` address block and its first three macros, which precede line 17825.

Consumers visible elsewhere in the AMD tree include `dce120_timing_generator.c`, `gmc_v9_0.c`, `dce120_hwseq.c`, `irq_service_dce120.c`, DCE 12.0 GPIO translation/factory code, and `dce120_resource.c`, all of which include `dce/dce_12_0_offset.h`. Actual read/write semantics depend on AMDGPU/DC register helper macros, base-index definitions, and companion mask/shift headers outside this chunk.

The naming and offsets mirror equivalent generated register headers for other DCE/DCN generations, so build correctness also depends on avoiding cross-generation macro/header mismatches.

## Risks And Invariants

- The chunk starts mid-block. Lines 17825-17845 are only the tail of `AZF0INPUTENDPOINT4`; the address-block comment and first three endpoint-4 macros are outside the requested slice.
- The file ends in this chunk. Removing or moving the final `#endif` would break the include guard for the whole header.
- Register names are the stable API. Renaming a macro can break compile-time consumers even if the numeric value stays unchanged.
- Numeric values are hardware contracts. A one-digit offset error can route reads/writes to the wrong indirect register and is unlikely to be caught by the C type system.
- Repeated endpoint groups must remain aligned. Endpoints 5-7 intentionally share the same per-endpoint offset pattern; accidental divergence should be treated as suspicious unless confirmed against the hardware register specification.
- The F2 codec block contains adjacent families with similar names, such as output pin controls versus input pin controls, and paired low/high channel-status or override entries. Mechanical edits risk swapping logically distinct registers.
- Several blocks are indexed arrays encoded as individually named macros (`AUDIO_DESCRIPTOR*`, `SINK_DESCRIPTION*`, CRC channel registers, VGA indexed registers). Adding/removing one name can break code that assumes contiguous register numbering.

## Unresolved Cross-Chunk References

- The start of the include guard and most earlier DCE 12.0 register-offset definitions are in preceding chunks.
- The beginning of `azf0inputendpoint4_inputendpointind` is outside this chunk, so this report cannot fully verify the endpoint-4 pattern.
- The generated source or hardware register database that produced these macros is not visible here.
- Companion field mask/shift definitions and register access helper macros are outside this range.
- Runtime consumers that read or write these offsets are outside this header chunk; this slice alone cannot prove which of the defined constants are actively used.

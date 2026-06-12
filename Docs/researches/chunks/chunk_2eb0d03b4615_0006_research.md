# Chunk Research: chunk_2eb0d03b4615_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 13116-14114

## Scope

This chunk is the final segment of a generated AMD DCN 1.0 register-offset header. It contains C preprocessor constants for Azalia/HD-audio indirect register indices and ends with the file's closing `#endif`. There are no functions, structs, variables, inline helpers, executable statements, loops, or branches.

The range starts inside the `azinputendpoint_f2codecind` address block that began before this chunk. It then covers the complete visible `azroot_f2codecind` root/function block, all visible `azf0stream0..15_streamind` stream blocks, all visible `azf0endpoint0..7_endpointind` output endpoint blocks, and all visible `azf0inputendpoint0..7_inputendpointind` input endpoint blocks.

## API Surface

The exported API is a set of `#define` names in the `ix*` namespace. Consumers include this header and pass these constants to AMDGPU/DCN register access helpers as indirect register indices.

Visible macro families:

- `ixAZALIA_F2_CODEC_INPUT_*`: tail of a function-2 input endpoint codec block, including multichannel enables, HBR, LPIB snapshot/value/timer, input status, infoframe, channel status, and input-pin capability parameter offsets.
- `ixAZALIA_F2_CODEC_ROOT_*` and `ixAZALIA_F2_CODEC_FUNCTION_*`: root/function-level codec parameter and control offsets for vendor/device ID, revision ID, subordinate node counts, power state, subsystem ID response words, converter synchronization, reset, group type, supported size/rates, stream formats, and power states.
- `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`: sixteen repeated stream-indirect blocks. Each block exports five offsets: FIFO size control, latency counter control, worst-case latency count, cumulative latency count, and cumulative request count.
- `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*`: eight repeated output endpoint-indirect blocks. Each block exports converter parameter/control offsets, pin parameter/control offsets, audio descriptor offsets 0-13, sink info offsets 0-8, multichannel and HBR/lipsync controls, hot-plug and unsolicited-response controls, channel-status override offsets, LPIB and format/coding status offsets, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status offsets.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: eight repeated input endpoint-indirect blocks. Each block exports input converter parameter/control offsets and input pin parameter/control offsets for unsolicited response, input pin sense, widget control, multichannel enables, HBR, channel allocation, hot plug, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input status, and infoframe.

All address-block comments in this range show `base address: 0x0`, so the values are relative indices for their selected indirect block rather than standalone MMIO byte addresses.

## Control Flow

There is no software control flow in this chunk. The preprocessor only publishes numeric constants.

The implied consumer flow is:

1. Select the correct Azalia/DCN indirect register aperture or endpoint block in driver code.
2. Use one of these `ix*` constants as the indirect register index.
3. Read or write the corresponding hardware register through AMDGPU display/audio register helpers.
4. For packed fields, pair these offsets with companion shift/mask headers and `REG_GET_FIELD` or `REG_SET_FIELD` style macros.

The repeated stream and endpoint blocks imply instance-based driver logic outside this file: stream number, output endpoint number, or input endpoint number is selected by choosing the matching macro family. This header does not provide arrays or calculation helpers for deriving endpoint offsets programmatically.

## State And Side Effects

The macros themselves create no runtime state and have no direct side effects. They affect compilation by defining symbolic names for hardware register indices.

When used by driver code, these constants address hardware state such as:

- Azalia codec identity, revision, subordinate node counts, power state, converter synchronization, and reset.
- Stream FIFO sizing, latency counters, cumulative latency, and cumulative request counters for streams 0-15.
- Output endpoint converter format, stream/channel IDs, digital converter state, stripe/ramp/GTC controls, audio descriptors, sink information, hot-plug audio enablement, unsolicited responses, multichannel mode, channel-status overrides, LPIB snapshots, coding/format state, keepalive, and audio interrupt status.
- Input endpoint converter format, stream/channel IDs, digital converter state, input pin presence/status, multichannel and HBR settings, channel allocation, hot-plug/unsolicited response controls, LPIB status, input status control, and infoframe state.

Correctness depends on the driver using the proper indirect address/data path and preserving unrelated register fields during read-modify-write operations. This offset header does not encode read-only/write-only semantics, write-one-to-clear bits, reset values, power-domain requirements, polling rules, or ordering constraints.

## Dependencies

Primary dependencies visible from this chunk:

- Companion DCN 1.0 shift/mask headers, especially the matching `dcn_1_0_sh_mask.h`, are needed to interpret fields inside the registers named here.
- AMDGPU/DCN register access infrastructure is needed to map `ix*` indices to actual indexed register reads and writes.
- Hardware register database/specification is the authority for reset values, legal field values, access permissions, and sequencing.
- Adjacent chunks of this same file are required for the include guard opening, earlier DCN register offset groups, and the beginning of the `azinputendpoint_f2codecind` block.

The visible address-block names are metadata for generated register tables. They are not C symbols, but they document which indirect register namespace each group belongs to.

## Risks And Invariants

- Boundary incompleteness: line 13116 starts after earlier `azinputendpoint_f2codecind` offsets such as converter controls and channel allocation, so this chunk only sees that block's tail.
- The file ends at line 14114 with `#endif`; any file-level include guard name and generation banner are outside this chunk.
- Repetition is intentional. Stream blocks 0-15 use the same five local offsets, output endpoint blocks 0-7 use the same 71-offset layout, and input endpoint blocks 0-7 use the same 23-offset layout.
- Identical numeric offsets across endpoint instances are expected because each instance is selected through its own indirect block. Treating the values as globally unique MMIO addresses would be wrong.
- Macro names are long and similar. Mixing `AZF0ENDPOINT*` output macros with `AZF0INPUTENDPOINT*` input macros, or using the wrong endpoint number, can compile cleanly while addressing the wrong hardware register.
- Generated-header edits are high risk: a wrong constant silently changes low-level display-audio hardware programming and is unlikely to be caught by type checking.
- The `ix*` prefix indicates register indices only; bit masks and shifts are intentionally absent from this offset header.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of the `azinputendpoint_f2codecind` address block and for the macros immediately before `ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL0_ENABLE`.
- Earlier chunks are needed for the file-level include guard opening, licensing/generation context, and other DCN 1.0 register offset namespaces.
- Companion shift/mask chunks are needed to map each offset to individual bit fields and to understand read-modify-write field composition.
- Driver implementation outside this header is needed to identify which Azalia/DCN register helpers consume these constants, how endpoint instances are selected, and which status/interrupt registers require explicit acknowledgement.

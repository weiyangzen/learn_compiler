# Chunk Research: chunk_691fd44d22a8_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 15514-15686

## Scope

This chunk is the final section of the generated DCN 3.1.6 register-offset header. It contains preprocessor constants for Azalia F0 codec input endpoint indirect registers, covering the tail of `AZF0INPUTENDPOINT1`, the complete repeated blocks for `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7`, and the closing `#endif` for the `_dcn_3_1_6_OFFSET_HEADER` include guard.

There is no executable C control flow in this chunk. Its public surface is a set of `#define` constants consumed by AMDGPU display/audio register access code and related generated register-description headers.

## APIs and Register Constants

The API exported here is macro-based: each `ixAZF0INPUTENDPOINT<N>_...` macro names an indirect register offset for endpoint `N`, with `N` in the visible range 1-7.

The chunk starts mid-block for endpoint 1 and exposes only the final pin-control offsets:

- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL` = `0x0054`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` = `0x0055`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` = `0x0056`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL` = `0x0064`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB` = `0x0065`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` = `0x0066`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` = `0x0067`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` = `0x0068`

For endpoints 2-7, each `addressBlock: azf0inputendpoint<N>_inputendpointind` block has base address `0x0` and defines the same offset map:

- Converter parameter/control offsets:
  - `AUDIO_WIDGET_CAPABILITIES` = `0x0001`
  - `CONVERTER_FORMAT` = `0x0002`
  - `CHANNEL_STREAM_ID` = `0x0003`
  - `DIGITAL_CONVERTER` = `0x0004`
  - `STREAM_FORMATS` = `0x0005`
  - `SUPPORTED_SIZE_RATES` = `0x0006`
- Input pin parameter/control offsets:
  - `AUDIO_WIDGET_CAPABILITIES` = `0x0020`
  - `CAPABILITIES` = `0x0021`
  - `UNSOLICITED_RESPONSE` = `0x0022`
  - `RESPONSE_INPUT_PIN_SENSE` = `0x0023`
  - `WIDGET_CONTROL` = `0x0024`
  - `MULTICHANNEL_ENABLE` = `0x0036`
  - `MULTICHANNEL_ENABLE2` = `0x0037`
  - `RESPONSE_HBR` = `0x0038`
  - `CHANNEL_ALLOCATION` = `0x0053`
  - `HOT_PLUG_CONTROL` = `0x0054`
  - `UNSOLICITED_RESPONSE_FORCE` = `0x0055`
  - `RESPONSE_CONFIGURATION_DEFAULT` = `0x0056`
  - `LPIB_SNAPSHOT_CONTROL` = `0x0064`
  - `LPIB` = `0x0065`
  - `LPIB_TIMER_SNAPSHOT` = `0x0066`
  - `INPUT_STATUS_CONTROL` = `0x0067`
  - `INFOFRAME` = `0x0068`

These names follow the AMD generated-register convention where `ix` denotes an indirect-index register offset rather than a full MMIO address. The matching endpoint number is encoded in the macro name, while the offset values are identical across endpoint instances.

## Control Flow

This header chunk has no functions, branches, loops, or runtime sequencing. Its only compile-time control-flow element is the terminal `#endif`, which closes the include guard opened near the top of the file.

Runtime control flow is external: users of these constants select an endpoint block, use the corresponding `ixAZF0INPUTENDPOINT<N>...` macro as the indirect register index, and access the hardware through AMDGPU register read/write helpers defined outside this file.

## State and Data Model

The chunk does not declare storage or mutate software state. It contributes immutable compile-time integer constants to translation units that include `dcn_3_1_6_offset.h`.

Hardware state represented by these constants includes:

- Per-endpoint input converter capabilities and stream programming state.
- Per-endpoint input pin capabilities, hot-plug/unsolicited-response handling, widget control, multichannel/HBR support, channel allocation, LPIB snapshot/status registers, and infoframe-related state.
- Repeated Azalia F0 input endpoint instances 2-7, plus the final pin-control register indices for endpoint 1.

The `base address: 0x0` comments identify these as offsets within endpoint indirect-address spaces, not standalone absolute DCN register addresses. Full addressing depends on external index/data register mechanics and endpoint selection.

## Dependencies

This chunk depends on the surrounding generated header structure:

- The include guard `_dcn_3_1_6_OFFSET_HEADER`, opened earlier in the file and closed here.
- Earlier portions of this same file that define the Azalia controller, codec, output endpoint, and input endpoint 0/1 constants omitted from this line range.
- Companion generated headers in the same ASIC register family, especially mask/shift headers, that define bitfields for the register offsets named here.
- AMDGPU display/audio register access code that interprets `ix*` constants as indirect register indices and pairs them with the correct indexed-register access path.

The visible names are mirrored by similar endpoint blocks in other ASIC offset headers, indicating a generated hardware-description source rather than hand-authored driver behavior.

## Risks and Invariants

- The repeated endpoint maps must stay identical across endpoints 2-7. A single incorrect offset would misprogram only one audio input endpoint and could be hard to diagnose because the macro names differ only by endpoint number.
- Callers must not treat these `ix*` values as absolute MMIO addresses. They are small indirect offsets under endpoint-specific address blocks.
- The chunk begins in the middle of endpoint 1. Any analysis of the full endpoint 1 register surface must include the preceding chunk where converter and earlier pin-control offsets are defined.
- The closing `#endif` means this is the physical end of the header. Accidentally appending definitions after this guard would make them unprotected by the include guard.
- The line range contains constants only, so semantic validation depends on external generated-register consistency checks or comparison against AMD hardware register specifications.

## Unresolved Cross-Chunk References

- The beginning of `AZF0INPUTENDPOINT1` is outside this chunk. Its converter offsets and earlier input pin offsets must be recovered from the preceding line range to describe endpoint 1 completely.
- `AZF0INPUTENDPOINT0` and earlier Azalia input/output/controller address blocks are defined before this chunk and are needed to understand how the eight input endpoint blocks fit into the whole DCN 3.1.6 Azalia register map.
- Bitfield definitions for the named registers are not present in this offset header chunk; they should be in companion mask/shift generated headers for DCN 3.1.6.
- The actual indexed register read/write mechanism is implemented outside this generated header in AMDGPU/DC display code. This chunk only supplies numeric indices.

# Chunk Research: chunk_d323ba39364f_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 54474-56598

## Scope

This chunk is the final slice of the generated DCN 3.2.1 shift/mask header. It contains C preprocessor bitfield definitions for Azalia/HDA codec endpoint registers and ends with the file's closing `#endif` at line 56598.

The range is data-only header content. It has no structs, enums, functions, inline helpers, or executable statements. It begins inside the `AZF0ENDPOINT7` output endpoint register group, then defines complete repeated `azf0inputendpointN_inputendpointind` address blocks for input endpoints 0 through 7.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 1,902 `#define` directives: 951 shift constants and 951 mask constants.
- All visible constants are bitfield metadata, not register offsets. Register addresses come from the companion `dcn_3_2_1_offset.h` header.
- The line range closes the full include guard for `dcn_3_2_1_sh_mask.h`; there is no following source content after line 56598.

The opening partial output-endpoint tail covers `AZF0ENDPOINT7_AZALIA_F0_*` fields for:

- codec pin digital output activity, LPIB snapshot/position/timer values, coding type, format-change state and acknowledgement, wireless display identification, remote keepalive capability/enable, audio enable status, and audio enabled/disabled/format-changed interrupt status.

Each input endpoint block from `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` repeats the same register-field shape:

- Input converter audio widget capabilities: channel capability, amplifier presence/override, format override, stripe, processing widget, unsolicited response support, connection list, digital/power/LR-swap flags, delay, and widget type.
- Input converter format and stream controls: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, digital converter flags (`DIGEN`, validity/config/preemphasis/copy/non-audio/professional/level/category code), and keepalive.
- Input converter stream-format and supported-size/rate capability bitmaps.
- Input pin audio widget and pin capabilities: jack/impedance detection, headphone/output/input capabilities, balanced I/O, HDMI/DP flags, VREF control, and EAPD capability.
- Input pin controls and responses: unsolicited response tag/enable, input pin sense impedance and presence detect, input widget enable, HBR capability/enable, channel allocation, hot-plug clock-gating/audio-enabled state, forced unsolicited response payload, default configuration fields, LPIB snapshot/position/timer, input activity/channel layout status, and audio infoframe fields.
- Two multichannel control registers per endpoint split channels 0-3 and 4-7. Each channel has enable, mute, and 4-bit channel-ID fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by AMD display code through token-pasting register helper macros.

The typical consuming flow is:

1. DCN 3.2.1 code includes `dcn_3_2_1_offset.h` and this matching `dcn_3_2_1_sh_mask.h`.
2. Register-list or field-list macros paste a register name and field suffix into `reg...` offset constants plus `...__SHIFT`/`..._MASK` constants.
3. Helper macros build absolute MMIO addresses from the offset header and use the shift/mask constants to read, write, or update fields.

For this specific chunk, visible consumers include DCN 3.2.1 resource setup in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, which includes both DCN 3.2.1 generated headers and defines register helper macros such as `SR`, `SRI`, and field-selection forms. Audio endpoint register construction also follows shared DCE/DCN audio patterns such as `SRI(AZALIA_F0_CODEC_ENDPOINT_INDEX, AZF0ENDPOINT, id)` and `SRI(AZALIA_F0_CODEC_ENDPOINT_DATA, AZF0ENDPOINT, id)` in nearby resource/audio headers.

## State And Data Effects

- The chunk itself has no mutable program state and performs no hardware access.
- Its constants affect hardware state indirectly when consumers program Azalia/HDA codec endpoint registers.
- The visible fields describe state for HDMI/DP audio input endpoint capabilities, stream format negotiation, audio pin presence and hot-plug status, unsolicited responses, high bit rate audio, LPIB stream position snapshots, audio infoframe status, channel layout/allocation, and multichannel enable/mute/channel mapping.
- Mask/shift pairs must be interpreted together. For example, a field's mask identifies the occupied bits in the 32-bit register and the shift gives the least-significant bit position used by register update helpers.
- Endpoint instance numbers are part of the ABI-like macro names. `AZF0INPUTENDPOINT3_...` and `AZF0INPUTENDPOINT4_...` have the same field layout but target different generated register symbols.

## Dependencies

- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, which supplies `reg...` addresses and `reg..._BASE_IDX` selectors for the same DCN 3.2.1 hardware map.
- DCN 3.2.1 display resource code includes this header from `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`.
- Register access depends on AMD display helper macros from `reg_helper.h` and resource-specific token-pasting macros that combine offset, base index, field shift, and field mask constants.
- Audio endpoint programming depends on common DCE/DCN audio abstractions under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`, especially register-list shapes for Azalia codec endpoint index/data registers.
- Hardware semantics are tied to the generated DCN 3.2.1 ASIC register database. This header records field positions but not reset values, access permissions, side effects, or verb-level codec protocol behavior.

## Risks And Invariants

- Numeric fidelity is the core invariant. Changing a shift or mask can make a field update modify the wrong bits while still compiling cleanly.
- Every visible field has a paired shift and mask in this chunk. Validators should preserve one-to-one pairing by exact `<REGISTER>__<FIELD>` stem.
- The chunk starts mid-address-block. The preceding chunk owns earlier `AZF0ENDPOINT7` output endpoint fields, including the register comments and field families before `DIGITAL_OUTPUT_STATUS`.
- The eight input endpoint blocks are intentionally repetitive. Copy/paste or generation errors that mix endpoint instance numbers would compile but route field metadata to the wrong endpoint register names.
- Multichannel masks use packed 8-bit lanes with enable/mute/channel-ID subfields; incorrect channel-ID masks can corrupt adjacent mute/enable bits or neighboring channel IDs.
- Some masks use high bits such as `PRESENCE_DETECT_MASK 0x80000000L`, `INFOFRAME_VALID_MASK 0x80000000L`, and hot-plug `AUDIO_ENABLED_MASK 0x80000000L`. Signedness-sensitive consumers must keep these as unsigned bit masks in practice even though the generated suffix is `L`.
- Full-width masks such as `LPIB_MASK 0xFFFFFFFFL`, `LPIB_TIMER_SNAPSHOT_MASK 0xFFFFFFFFL`, and stream format bitmaps should not be treated as narrow fields.
- Manual edits are high risk because the file is generated. Regeneration from the authoritative ASIC source is safer than hand-adjusting individual masks unless the hardware erratum is explicit.

## Unresolved Cross-Chunk References

- Lines before 54474 contain the include guard, earlier DCN 3.2.1 shift/mask definitions, and the start of the `AZF0ENDPOINT7` output endpoint block. This chunk only sees its tail.
- Register offsets, base-index selectors, and absolute address construction are outside this file in `dcn_3_2_1_offset.h` and in the DCN resource helper context.
- Runtime code that decides when to program audio endpoint fields is outside this generated header, primarily in DCN resource/audio/display stream code and the broader HDA/Azalia handling paths.
- Field reset values, read/write permissions, write-one-to-clear behavior, and any side effects are not represented by this chunk.
- The hardware generator/source database that explains why these endpoint blocks are repeated, why each field occupies its numeric position, and whether any field is reserved on a specific SKU is not visible here.

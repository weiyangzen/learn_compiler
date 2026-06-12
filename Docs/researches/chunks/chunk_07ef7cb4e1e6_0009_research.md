# Chunk Research: chunk_07ef7cb4e1e6_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 20008-22091

## Scope

This chunk is the final slice of the DCN 2.0.1 generated register shift/mask header. It starts inside the `DC_GPIO_HPD_A` register bitfield definitions, continues through DC GPIO HPD/AUX pad-control fields, then covers the Azalia F0 audio endpoint and input-endpoint register field definitions, and ends with the header guard `#endif`.

The file is pure preprocessor data: every visible symbol is a `#define` for a register field shift or mask, except for address-block comments and the closing include guard. There are no C functions, structs, enums, initializers, or executable statements in this range.

## APIs And Data Defined

- The chunk contributes macros named in the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` style. The suffix values are bit positions and bit masks for 32-bit AMD display/audio hardware registers.
- The opening lines complete `DC_GPIO_HPD_A` for HPD pins 5 and 6 plus HPD1-HPD6 masks. The corresponding comment and HPD1-HPD4 shift definitions are outside the chunk.
- DC GPIO/PHY pad-control groups include `DC_GPIO_HPD_EN`, `DC_GPIO_HPD_Y`, `DC_GPIO_PAD_STRENGTH_1`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_1` through `_5`, and `AUXI2C_PAD_ALL_PWR_OK`. These expose HPD enable/state, pad strength, AUX/DDC wake/enable/powerdown selection, comparator/resistor/bias tuning, DP/DN swap, I2C mode, VOD tuning, and pad power-ok fields.
- `addressBlock: azf0endpoint0_endpointind` and `addressBlock: azf0endpoint1_endpointind` define output/audio endpoint 0 and 1 Azalia F0 codec converter and pin fields. The visible register families cover audio widget capabilities, converter format, stream/channel IDs, digital converter control, stream formats, supported size/rates, stripe/ramp/GTC controls, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable maps, lipsync/HBR response, sink info, hot-plug control, configuration defaults, channel-status override words, association/digital status, LPIB snapshots, coding/format change, wireless display identification, keepalive, audio enable status, and audio interrupt status.
- `addressBlock: azf0inputendpoint0_inputendpointind` appears twice. The first occurrence defines input converter and pin basics, then unexpectedly includes `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_CHANNEL_SPEAKER` and audio descriptor 0-13 macros before returning to an `AZF0INPUTENDPOINT0...MULTICHANNEL_ENABLE` block. The second occurrence repeats the input endpoint 0 converter/pin prefix and continues through multichannel enable2, HBR, channel allocation, hot-plug, unsolicited response force, configuration default, LPIB, input status, and infoframe fields.
- `addressBlock: azf0inputendpoint1_inputendpointind` mirrors the later input endpoint 0 coverage for input endpoint 1, ending at `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME`.
- The chunk closes `_dcn_2_0_1_SH_MASK_HEADER` at line 22091; the guard opening is outside this range.

## Control Flow

There is no local control flow. Runtime code consumes these macros through register-access helpers and register tables in DCN 2.0.1 display code.

The header is included by at least `irq_service_dcn201.c`, `dcn201_clk_mgr.c`, and `dcn201_resource.c`. Those translation units combine this mask header with address headers and local register-list macros so generated field names can be passed to read/modify/write helpers. The effective control flow is therefore outside this chunk: callers choose hardware operations, while this file supplies compile-time constants used to isolate or place bitfield values.

## State And Data Effects

- This chunk has no storage and mutates no software state by itself.
- Its constants affect hardware state indirectly when consumers use masks and shifts to write display, AUX/DDC/HPD, or Azalia audio registers.
- Incorrect HPD/AUX values can change connector hot-plug behavior, pad electrical characteristics, DDC/AUX communication, and wake/powerdown behavior.
- Incorrect Azalia values can affect HDMI/DP audio stream format, channel mapping, audio descriptor reporting, hot-plug/unsolicited response behavior, GTC/lipsync timing, LPIB snapshots, input activity reporting, and audio interrupt status handling.

## Dependencies

- The whole header depends on the include guard that begins before this chunk and ends here.
- These shift/mask macros are meaningful only with the matching DCN 2.0.1 register address definitions in neighboring generated ASIC register headers. The chunk does not define register addresses.
- Consumers depend on AMD display register helper macros that conventionally pair `REG_FIELD__SHIFT` and `REG_FIELD_MASK` definitions with `REG_SET`, `REG_GET`, `REG_UPDATE`, or generated register tables. Those helpers are outside this slice.
- Many symbols duplicate names and layouts from nearby ASIC generations. A representative search shows the same macro families in other `dce`, `dcn`, and `dpcs` sh/mask headers, so generation consistency across ASIC versions is an implicit dependency.
- The Azalia field naming follows HD Audio/HDMI/DP audio concepts such as converter format, stream ID, pin sense, unsolicited responses, channel allocation, ELD/sink info, HBR, and LPIB, but protocol constants and semantic decoding are not present here.

## Risks And Invariants

- Chunk boundary risk: line 20008 begins mid-register. Any per-chunk parser must join this with the prior `DC_GPIO_HPD_A` definitions to understand the full field set.
- Header-boundary risk: line 22091 is the final include-guard close. Removing or duplicating this line would break inclusion behavior for the entire generated header.
- Bitfield integrity is the main invariant. Each mask must match its shift and field width; stale masks can silently corrupt neighboring hardware fields during read/modify/write operations.
- Several fields intentionally skip or reserve bit positions, for example `HPD12_SPARE0` has a shift without a matching mask in `DC_GPIO_HPD_EN`, and `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` is a comment with no visible defines. Consumers or generators must not assume every commented field group has a complete shift/mask pair.
- The duplicated `azf0inputendpoint0_inputendpointind` address-block comment and embedded `AZF0ENDPOINT2...` output-style pin descriptor names inside the input-endpoint area are notable generated-structure anomalies. They may be intentional hardware naming, generator carryover, or a source-data quirk; changing them by hand risks breaking code that expects these exact macro names.
- Macro names are globally visible after inclusion. Because many ASIC headers define identical unprefixed register-field names, the build must include only the intended ASIC mask header in a translation unit or isolate definitions by generated register-list conventions.
- The `L` suffix and 32-bit hexadecimal masks must be preserved. Formatting or type-normalization tools should not reinterpret `0x80000000L` or `0xFFFFFFFFL` in ways that alter preprocessor arithmetic on supported compilers.

## Unresolved Cross-Chunk References

- The beginning of `DC_GPIO_HPD_A` and the preceding DC GPIO/HPD mask context are before this chunk.
- The include guard opening and file-level license are before this chunk; only the closing `#endif` is visible here.
- Matching register address macros for all fields are outside this file or outside this chunk, so this slice alone cannot map fields to MMIO offsets.
- The generated source or schema that produced the duplicate input endpoint 0 block and endpoint2-prefixed descriptor run is not visible.
- Actual use sites for the Azalia endpoint/input endpoint fields are outside this chunk; this report can identify the fields but not the full runtime programming sequence.
- Tests or hardware validation paths that verify these masks against DCN 2.0.1 silicon/register specs are outside the requested range.

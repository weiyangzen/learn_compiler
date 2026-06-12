# Chunk Research: chunk_4dadaccbc607_0023

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 54491-56757

## Scope

This chunk is part of the generated AMD DCN 3.2.0 register shift/mask header. It contains preprocessor APIs only: `#define` constants for register bitfield shifts and masks, grouped by generated register comments and address-block comments. There are no functions, structs, enums, executable statements, or include directives in this line range.

The range contains 2029 `#define` lines: 1014 `__SHIFT` constants and 1015 `_MASK` constants. The one-extra mask count is explained by the chunk starting at the final mask for `AZF0ENDPOINT7_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`; the matching earlier fields are in the previous chunk.

## API Surface

The public API exposed by this chunk is the generated macro namespace used by AMD display/audio register helpers. Each complete register field normally has a pair:

- `REGISTER__FIELD__SHIFT`: bit position of the field.
- `REGISTER__FIELD_MASK`: raw bit mask for the field.

Major groups in this range:

- `AZF0ENDPOINT7_AZALIA_F0_*` tail fields at lines 54491-54568: channel-status override register tail, endpoint pin association, digital output active state, LPIB snapshot state, coding type, format-change state, wireless-display identification, remote keepalive, audio enable state, and audio enabled/disabled/format-changed interrupt status.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` at lines 54575-56637: eight repeated input endpoint blocks. Each endpoint instance defines the same converter and input-pin register fields, using the endpoint number in the macro prefix.
- Per input endpoint, converter fields include audio widget capabilities, converter format, channel/stream ID, digital converter controls, stream format capabilities, and supported sample size/rate capabilities.
- Per input endpoint, input pin fields include audio widget capabilities, pin capabilities, unsolicited response control/force, input pin sense response, widget input enable, multichannel enable for channels 0-7, HBR capability/enable, channel allocation, hot-plug/audio-enabled control, configuration default fields, LPIB snapshot fields, input activity/channel layout status, and received infoframe metadata.
- `c20_phy_cr0_rdpcspipecrind` starts at line 56639. This chunk includes C20 PHY CR0 ID code fields and the beginning of supervisor digital override fields: reference-clock override registers, MPLLA/MPLLB divider override registers, HDMI override, and MPLLA override registers 0 and 1.
- The final visible line, 56757, is only the comment for `C20_PHY_CR0_SUP_DIG_MPLLA_BW_LOW_OVRD_IN`; its shift/mask definitions are outside this chunk.

## Control Flow

There is no software control flow in this header chunk. The operational sequencing is implicit in the hardware register fields:

- Azalia endpoint interrupt triplets expose flag, mask, and type fields for audio enabled, disabled, and format-changed events. Driver code can observe the flag, gate interrupt delivery through the mask bit, and interpret the event type field.
- Endpoint format handling is represented by `FORMAT_CHANGED`, `FORMAT_CHANGED_ACK_UR_ENABLE`, `FORMAT_CHANGE_REASON`, and `FORMAT_CHANGE_RESPONSE`, implying a hardware-to-driver notification and response path for codec format changes.
- Input endpoint converter setup is represented by selecting the HDA stream/channel ID, programming converter format fields such as channel count, sample size, base divisor/multiple/rate, and toggling digital converter state such as `DIGEN`, validity/professional/non-audio bits, channel-status category code, and keepalive.
- Input endpoint pin control models detection and notification flow: pin sense/presence fields, unsolicited response tag/enable, forced unsolicited payload, hot-plug/audio enabled state, input activity UR enables, and infoframe-valid metadata.
- Multichannel routing uses two packed registers per endpoint. `MULTICHANNEL_ENABLE` carries channels 0-3 and `MULTICHANNEL_ENABLE2` carries channels 4-7, with enable, mute, and channel ID subfields for each lane.
- C20 PHY control is override-oriented. Most reference-clock, divider, HDMI, and MPLL fields pair an override value or selector with an `*_OVRD_EN` bit, indicating software must set both the desired value and the corresponding enable bit for an override to take effect.

## State

This chunk defines hardware state surfaces, not software storage:

- `AZF0ENDPOINT7` tail state includes IEC 60958 channel numbers, association info, output active status, link-position snapshot and timer snapshot values, coding type, format-change reason/response, remote keepalive capability/enable, and audio interrupt flags/masks/types.
- Each `AZF0INPUTENDPOINT[0-7]` converter state includes HDA widget capability bits, stream format support, supported audio rates/bit depths, channel/stream binding, digital converter control state, and channel-status bits.
- Each input pin state includes pin capability bits for impedance/jack/headphone/output/input/HDMI/DP/VREF/EAPD, presence detect and impedance sense, input enable, channel allocation, HBR support, hot-plug/audio enabled state, configuration default fields, LPIB values, input activity/channel layout, and audio infoframe fields.
- C20 PHY CR0 state includes 16-bit ID code low/high values and override state for reference clock enable/divide/source/range, bandgap, clock detect, low-power alternate reference clock selection, MPLLA/MPLLB divider clocks and multipliers, HDMI mode/dividers, and MPLLA enable/clock-divider/bandwidth/frequency selector fields.

## Dependencies

- These macros depend on companion address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` or related generated DCN 3.2.0 offset/address headers. For example, this chunk's Azalia macros pair with indexed address constants such as `ixAZF0ENDPOINT7_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS` and `ixAZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`.
- Consumers rely on AMD GPU register helper macros elsewhere in the driver to combine an address macro with a generated `__SHIFT`/`_MASK` pair for field extraction and update. This chunk only provides the field metadata.
- The `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` blocks are mechanically repeated; call sites that index endpoints must map software endpoint IDs to the matching generated prefix and indexed register address block.
- The C20 PHY definitions depend on the surrounding PHY CR indexed register access path. Address definitions for these `C20_PHY_CR0_*` names may be in another generated offset/header partition rather than the Azalia-oriented offsets visible near this chunk.
- Similar macro names exist in other ASIC-family headers such as DCE and other DCN versions. Translation units must include the intended ASIC header set to avoid mixing offsets from one generation with masks from another.

## Risks

- This is generated hardware ABI data. Any manual edit to a shift or mask can silently corrupt audio routing, interrupt handling, hot-plug/input detection, infoframe interpretation, or PHY override programming.
- The chunk begins mid-register with only `AZF0ENDPOINT7_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_CGMS_A_VALID_MASK`; its related shift and preceding masks are outside the range. Isolated parsers must tolerate incomplete register groups at chunk boundaries.
- Field names ending in `MASK` generate double-suffixed macros such as `AUDIO_ENABLED_MASK_MASK`, `AUDIO_DISABLED_MASK_MASK`, and `AUDIO_FORMAT_CHANGED_MASK_MASK`. Tooling must distinguish a hardware field named `*_MASK` from the generated bitmask suffix.
- Many Azalia fields use full-width `0xFFFFFFFFL` masks for payload-like values, while C20 PHY fields are mostly 16-bit masks such as `0xFFFFL`, `0x01FEL`, and `0xFC00L`. Consumers and analysis tooling should not assume a uniform register width from formatting alone.
- Several high-bit masks use signed-looking top bits, for example `0x80000000L`, `0xC0000000L`, and `0xF0000000L`. Code should preserve unsigned register-helper conventions instead of doing ad hoc signed arithmetic.
- The eight input endpoint blocks are near-identical. Mechanical edits or code generation checks must preserve every endpoint number in both the register macro prefix and the address-block mapping.
- C20 PHY override registers include reserved fields. Writing composed values without preserving reserved bits could disturb undocumented PHY state.
- The final C20 register comment has no visible definitions in this chunk, so treating every comment as a complete register would produce a false empty or malformed register entry.

## Unresolved Cross-Chunk References

- Previous chunk: completion of `AZF0ENDPOINT7_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4` is needed to see the matching shift fields and all masks preceding the lone line 54491 mask.
- Previous chunk: the start of the `AZF0ENDPOINT7` endpoint block and its earlier converter/pin fields are outside this range, so this chunk only documents its tail.
- Next chunk: `C20_PHY_CR0_SUP_DIG_MPLLA_BW_LOW_OVRD_IN` starts at line 56757 but its field definitions are after this range.
- Next chunk: subsequent C20 PHY CR0 supervisor/PLL/pipe override and status registers are needed to understand the complete PHY control surface.
- Per-file merged research should reconcile this chunk with generated offset headers and adjacent chunks to ensure every register comment has both address and shift/mask coverage.

# Chunk Research: chunk_a76dd55615d6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 3173-5540

## Overview

This chunk is a generated AMD DCN 4.2.0 register shift/mask header region for Azalia F0 endpoint registers. It contains only preprocessor constants and address-block comments; there are no functions, declarations with storage, inline helpers, conditionals, or executable statements.

The visible range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` masks, continues through the remainder of endpoint 0, contains full macro blocks for endpoints 1, 2, and 3, and ends in the middle of endpoint 4 `AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` before that register's masks appear on the following lines.

Across the requested lines there are 2,055 `#define` entries. The constants follow the generated AMD register naming convention:

- `...__FIELD__SHIFT` gives the bit offset of a field.
- `...__FIELD_MASK` gives the unshifted bit mask for that field.
- Comment lines identify the logical register group, and `// addressBlock: azf0endpointN_endpointind` marks endpoint-indirect address blocks.

## APIs and Interfaces

The exported interface is the set of C preprocessor macros for register-field extraction and composition. Consumers include DCN 4.2 display code that includes `dcn/dcn_4_2_0_offset.h` together with this file, such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`

The matching address constants live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, where the same endpoint registers are exposed as `ixAZF0ENDPOINTN_...` offsets. This chunk supplies field layout only; it does not supply register addresses or base indices.

Major macro families visible in this chunk include:

- Endpoint 0 pin-side tail: pin parameter capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel enable/mode, sink info, hot-plug control, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change status, remote keepalive, audio enable/disable/format interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Endpoints 1-3 full blocks: converter debug/capability/format/channel-stream/digital-converter/rate/stripe/ramp macros followed by the same pin-side macro families listed above.
- Endpoint 4 prefix: converter macros, pin widget/capability macros, basic pin controls, ACP data, audio descriptors 0-13, and the shift half of multichannel-pair enable.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual:

- Endpoint 0 continues from previous lines and completes before endpoint 1 begins.
- `// addressBlock: azf0endpoint1_endpointind`, `azf0endpoint2_endpointind`, `azf0endpoint3_endpointind`, and `azf0endpoint4_endpointind` introduce repeated endpoint-specific macro sets.
- Within each register group, all `__SHIFT` macros precede the corresponding `_MASK` macros.
- Endpoint 4 is incomplete at line 5540; its `MULTICHANNEL_ENABLE` masks and later pin-control groups continue after this chunk.

Runtime sequencing is determined by consumer code that reads or writes DCN/Azalia registers through the DRM AMD display register helper infrastructure. This header only makes the bit positions available to that code.

## State and Data Model

The chunk describes hardware register state for HDMI/DP audio over Azalia HDA-style endpoint widgets. It does not allocate kernel state itself.

Important state modeled by the macros:

- Converter stream format: number of channels, bits per sample, sample-base divisor/multiple/rate, and stream type.
- Converter stream routing: channel ID and stream ID.
- Digital converter control: `DIGEN`, validity/config/pre-emphasis/copyright/non-audio/professional/channel-status fields, and keepalive.
- Pin widget capabilities: digital, connection-list, unsolicited-response, processing, stripe, power-control, LR-swap, audio-channel capability, delay, and widget type fields.
- Pin capabilities: impedance sense, trigger requirement, jack detect, headphone drive, input/output capable, balanced I/O, HDMI, VREF, EAPD, and DP fields.
- Pin controls and responses: unsolicited response tag/enable/force, pin sense, out enable, speaker/channel allocation, HDMI/DP connection flags, extra connection info, LFE level, level shift, down-mix inhibit, lip-sync, HBR capability/enable, configuration default, hot-plug/audio-enabled status, coding type, and format-change acknowledgements.
- Audio data descriptors: descriptor slots 0-13 carry max channels, supported frequencies, descriptor byte 2, and in descriptor 0 an additional stereo-supported-frequencies byte.
- Multichannel controls: pair-mode `01/23/45/67` enable, mute, and channel-id fields plus single-channel `1/3/5/7` fields in the `ENABLE2` register for endpoints 0-3.
- Sink metadata: manufacturer/product IDs, sink-description length, two port ID words, and description bytes.
- IEC 60958 channel-status overrides: mode, source number, clock accuracy, word length, sampling frequency, original sampling frequency, coefficients, MPEG surround, CGMS-A, and per-channel numbers.
- LPIB and timer snapshots: lock, wrap count, LPIB value, and LPIB timer snapshot fields.
- Audio interrupt/status fields: audio enable status plus enabled/disabled/format-changed flag, mask, and type fields.

The numeric masks are mostly 32-bit values with an `L` suffix. Some masks consume high bits, for example `0x80000000L`, `0xF0000000L`, and `0xFFFFFFFFL`, so consumers must treat them as bit patterns rather than signed numeric magnitudes.

## Dependencies

This header depends on the broader generated ASIC register-header contract:

- `dcn_4_2_0_offset.h` supplies corresponding endpoint register offsets. Without it, these masks identify fields but not where the hardware registers are located.
- AMD display register helper macros, such as the local `REG_STRUCT`, `SR`, `SRI`, `REG_SET`, `REG_UPDATE`, or related patterns in display code, normally combine offset constants with these masks and shifts.
- The surrounding header guard and SPDX/copyright header are outside this chunk at the top of the file.
- Semantic names such as `AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_TYPE` and related enum values appear in other generated enum headers such as `navi10_enum.h` and `soc21_enum.h`; this chunk only provides raw bit positions.
- Hardware behavior is defined by the DCN 4.2/Azalia register specification, not by logic in this header.

## Risks and Edge Cases

- This file appears generated. Manual edits risk diverging from the authoritative register database and from matching offset/enum headers.
- The chunk boundaries split register definitions: endpoint 0's `AUDIO_WIDGET_CAPABILITIES` shifts are above line 3173, and endpoint 4's `MULTICHANNEL_ENABLE` masks are below line 5540. Any per-register analysis must merge adjacent chunks for complete field sets.
- Repeated endpoint blocks look mechanically identical but must not be collapsed by hand in this header because each endpoint macro name is part of the public preprocessor interface used by generated register lists and display code.
- High-bit masks with an `L` suffix can be signed on 32-bit long ABIs. Existing kernel register helper code usually treats masks as unsigned bitfields, but ad hoc arithmetic or comparisons could be error-prone.
- Field names ending in `_MASK` also appear as field names, producing macro names such as `AUDIO_ENABLED_MASK_MASK`. This is intentional generated naming, but it is easy to misread when searching or scripting.
- The masks and shifts encode hardware ABI. A one-bit error can silently misprogram audio routing, advertised audio capabilities, sink metadata, HBR support, unsolicited responses, or interrupt acknowledgement behavior.
- Because there is no executable code, compile coverage only proves macro syntax and referenced names; it does not validate that field values match silicon documentation.

## Unresolved Cross-Chunk References

- Lines before 3173 contain the beginning of endpoint 0 and the missing shifts for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`.
- Lines after 5540 contain the endpoint 4 `MULTICHANNEL_ENABLE` masks and the rest of endpoint 4, likely followed by endpoints 5-7 based on the matching offsets in `dcn_4_2_0_offset.h`.
- Full address mapping requires the corresponding `dcn_4_2_0_offset.h` chunk for `ixAZF0ENDPOINTN_...` values and base-index definitions.
- Full use sites are outside this chunk in DCN 4.2 resource, IRQ, GPIO, clock-manager, and DMUB code that include this mask header.
- The generation source for this header is not visible here, so any suspected mismatch must be resolved against the ASIC register generation inputs or official hardware register database.

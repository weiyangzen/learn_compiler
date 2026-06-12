# Chunk Research: chunk_aa820a42715e_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 62333-64603

## Scope

This chunk is a generated DCN 4.1.0 register shift/mask header slice for Azalia/HDA audio endpoint register fields. It contains C preprocessor constants only: no functions, structs, enums, includes, or executable statements.

The range starts inside `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, exposing only the final two ACP data mask defines for `ACP_TYPE_DEPENDENT_BYTE0` and `ACP_TYPE_DEPENDENT_BYTE1`. It then covers the remainder of the output endpoint 7 pin-control/audio status field definitions, complete input endpoint blocks 0 through 6, and the beginning of input endpoint 7 through `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES__PROCESSING_WIDGET_MASK`.

The chunk contains 2,271 lines, including 2,025 `#define` lines. Within this line range there are 1,015 visible `__SHIFT` macros and 1,010 visible `_MASK` macros; the mismatch is caused by the requested range starting and ending in the middle of register field groups.

## APIs And Data Defined

The public API surface is a set of preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed with matching register offset macros from `dcn_4_1_0_offset.h` and register access helpers that construct, read, write, or update bitfields. The naming convention is part of the API because AMD display code commonly uses token-pasting register/field macros.

Major output endpoint 7 groups in this chunk include:

- Audio descriptor fields `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, with repeated `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2` fields; descriptor 0 also exposes `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel configuration via `MULTICHANNEL_ENABLE`, `MULTICHANNEL_ENABLE2`, and `MULTICHANNEL_MODE`, mapping enable, mute, and channel-id bits for channel pairs or odd-numbered channels.
- HDMI/DP audio response and sink metadata registers: `RESPONSE_LIPSYNC`, `RESPONSE_HBR`, `SINK_INFO0` through `SINK_INFO8`, `HOT_PLUG_CONTROL`, `UNSOLICITED_RESPONSE_FORCE`, and `RESPONSE_CONFIGURATION_DEFAULT`.
- IEC 60958 channel-status override groups `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8`, covering mode/source, clock accuracy, word length, sampling frequency, original sampling frequency, CGMS-A, MPEG surround, and channel-number override fields.
- Runtime/status fields for association info, digital output activity, LPIB snapshot and timer state, coding type, format-change notification/acknowledgment, wireless display identification, remote keepalive, audio enable status, audio enabled/disabled/format-changed interrupt status, and endpoint fine-grain clock-gating reporting disable.

The complete input endpoint 0-6 blocks repeat the same register-field shape for each `azf0inputendpointN_inputendpointind` address block:

- Converter audio widget capabilities: channel capability, amplifier presence, override bits, format override, stripe, processing widget, unsolicited response support, connection list, digital/power-control/LR-swap flags, delay, and widget type.
- Converter format and stream routing: number of channels, bits per sample, sample divisor/multiple/base rate, stream type, channel id, stream id, digital converter status/control bits, stream formats, and supported sample sizes/rates.
- Input pin audio widget and pin capabilities: impedance sense, trigger/jack/headphone/output/input/balanced/HDMI/VREF/EAPD/DP capability bits.
- Input pin controls and responses: unsolicited response tag/enable, input pin sense, widget `IN_ENABLE`, multichannel enable/mute/channel-id fields, HBR capable/enable, channel allocation, hot-plug audio enable, forced unsolicited response payload, configuration default, LPIB snapshot/LPIB/timer registers, input activity/status notifications, and infoframe channel/allocation/valid fields.

Input endpoint 7 begins at line 64507 and is only partially included. The visible portion covers converter capabilities, converter format, channel/stream id, digital converter fields, stream formats, supported size/rates, and the first part of input pin audio widget capabilities.

## Control Flow

There is no runtime control flow in this header chunk. All effects are indirect through compile-time macro expansion in DCN 4.1.0 display/audio code.

The normal consuming flow is:

1. A DCN 4.1.0 source file includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` file.
2. Register-list macros bind a symbolic register offset to the corresponding field shift and mask macros.
3. Register access helpers use the `__SHIFT` and `_MASK` constants to pack bitfield values into 32-bit MMIO register writes or extract fields from MMIO reads.
4. Hardware state changes occur only when consumers use these constants to program Azalia endpoint registers.

Because this chunk is field metadata, a bad constant does not branch locally, but it can make downstream code update the wrong bits when enabling audio, programming stream formats, reporting hot-plug state, configuring channel allocation, or acknowledging status changes.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes itself. Its constants describe bit layout for hardware state owned by the DCN 4.1.0 Azalia controller and endpoint indexed register blocks.

Consumer-visible state represented by these fields includes:

- Audio format capabilities and advertised descriptors.
- HDMI/DP sink information, lip-sync values, HBR capability/enablement, and channel allocation.
- Per-endpoint multichannel enablement, mute state, and channel mapping.
- Digital converter and IEC 60958 channel-status override state.
- Hot-plug/audio-enabled state and unsolicited response payload/enable bits.
- Input stream and input pin status, including input activity, infoframe validity, LPIB counters, and timer snapshots.
- Interrupt status/mask/type bits for endpoint 7 audio enabled, disabled, and format-changed notifications.
- Endpoint clock-gating reporting control through `ENDPOINT_FGCG_REP_DIS`.

The masks use 32-bit values with an `L` suffix, while some narrower 16-bit style masks later in the file are outside this range. Field widths vary from single-bit booleans to full-register `0xFFFFFFFFL` data fields such as association info, stream formats, LPIB, and timer snapshots.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines field positions and masks, not register addresses.
- DCN 4.1.0 users include this file from:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- Higher-level dependencies are AMD display register access macros and helpers that combine offsets, base indexes, shifts, and masks. This file does not define those helpers.
- The field names mirror HDA/Azalia, HDMI, DisplayPort, and IEC 60958 concepts, so semantic correctness depends on the generated ASIC register database and audio/display hardware contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Changing a shift or mask can silently pack or extract the wrong bits from MMIO registers.
- Shift/mask pairs must stay aligned. For a field named `X`, `X__SHIFT` and `X_MASK` must describe the same bit range.
- The chunk boundaries are incomplete. Line 62333 begins after the shifts and earlier masks for `ACP_DATA`; line 64603 ends before the remaining masks for input endpoint 7 pin audio widget capabilities.
- Repeated input endpoint blocks 0-6 are intentionally near-identical except for the endpoint instance number. Copy/paste or generator errors that leave one prefix mismatched would still look plausible but would break token-pasting consumers or target the wrong endpoint.
- Output endpoint 7 and input endpoint N fields are similar but not interchangeable. For example, output pin widget control uses output-oriented fields in neighboring lines, while input endpoint pin widget control exposes `IN_ENABLE`.
- Some fields are status or acknowledgment related, such as `FORMAT_CHANGED`, input activity UR enables, and audio interrupt status masks. Incorrect masks can cause lost notifications or failure to acknowledge hardware events.
- Full-register masks such as `0xFFFFFFFFL` must be preserved as unsigned bit patterns in consumers; signedness assumptions in downstream code can be hazardous even though this header itself is conventional generated C.
- The `AUDIO_ENABLED_MASK_MASK`, `AUDIO_DISABLED_MASK_MASK`, and `AUDIO_FORMAT_CHANGED_MASK_MASK` names are mechanically generated from fields that include `MASK`; the doubled word is intentional and should not be "cleaned up."

## Unresolved Cross-Chunk References

- Lines before 62333 contain the start of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, including the `ACP_INDEX`, `SUPPORTS_AI`, `ACP_PACKET_ENABLE`, and `ACP_TYPE` shifts/masks plus the shifts corresponding to the two masks visible at this chunk's start.
- Lines after 64603 contain the rest of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, then the remaining input endpoint 7 pin capability/control/status fields.
- The preceding chunk likely contains earlier output endpoint 7 pin parameter/control fields such as pin capabilities, unsolicited response, pin sense, widget control, channel speaker, and the beginning of ACP data.
- The following chunk transitions after input endpoint 7 into later address blocks such as DSCC/DPCSSYS debug/PHY-related register fields, so endpoint 7 completion and the next hardware domain boundary must be merged across chunks.
- Actual register addresses, base indexes, and instance address blocks are unresolved here and require `dcn_4_1_0_offset.h` plus the DCN 4.1.0 register table consumers.

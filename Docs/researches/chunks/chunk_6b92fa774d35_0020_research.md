# Chunk Research: chunk_6b92fa774d35_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 47201-49570

## Scope

This chunk is a generated DCN 3.0.1 register bitfield shift/mask header slice for Azalia F0 endpoint indirect registers. It contains only preprocessor definitions and register-group comments; there are no C functions, types, or data initializers.

The range begins inside the `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` field group at line 47201, after two shift macros for the same register appeared just before the requested boundary. It then finishes the tail of endpoint0, contains complete repeated endpoint blocks for endpoint1, endpoint2, and endpoint3, and starts endpoint4 through the first two shift macros of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`. Lines after 49570 contain the remaining masks for that same register and subsequent endpoint4 fields.

Within the requested range there are 2050 `#define` macros: 244 with the `AZF0ENDPOINT0` prefix, 470 each for `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, and `AZF0ENDPOINT3`, and 396 for the partial `AZF0ENDPOINT4` block.

## APIs

- The public surface of this chunk is macro constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. These macros are intended for AMD register helper code that composes or extracts bitfields from 32-bit MMIO/indirect register values.
- Complete endpoint1-3 blocks expose the same field API for:
  - converter capabilities and controls: audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC delta/min/max registers;
  - pin capabilities and controls: pin audio widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker mapping, audio descriptors 0-13, multichannel enable/mode controls, lip-sync, HBR, sink information, hot-plug control, forced unsolicited response, configuration default, IEC 60958 channel-status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed state, wireless display ID, remote keepalive, audio enable state, and audio enabled/disabled/format-changed interrupt status;
  - field-level constants for each register, such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `DIGEN`, `KEEPALIVE`, `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `AUDIO_ENABLED`, `UNSOLICITED_RESPONSE_FORCE`, and interrupt `FLAG`/`MASK`/`TYPE`.
- Endpoint0 is represented only from descriptor10 tail onward. Endpoint4 is represented only from converter capability through the start of `CODEC_CS_OVERRIDE_3`.
- The matching register address/index macros are outside this file in `dcn_3_0_1_offset.h`, including endpoint indirect data/index registers and `ixAZF0ENDPOINTn_*` register indices.

## Control Flow

There is no executable control flow in this chunk. All behavior is compile-time macro substitution.

The implied runtime control flow is in consumers that:

1. select an Azalia endpoint indirect register index from the matching offset header;
2. read or write the endpoint data register through display register access helpers;
3. use these `__SHIFT` and `_MASK` constants, usually through AMD field helper macros, to isolate or construct individual fields;
4. repeat the same pattern across endpoint instances by choosing the endpoint-specific macro prefix.

Because endpoint1-3 are structurally repeated and endpoint4 begins the same pattern, control flow outside this chunk can be table-like even though the preprocessor API itself is fully expanded per endpoint.

## State

- This chunk defines no storage and maintains no runtime state.
- The state represented by the macros is hardware state in Azalia F0 endpoint indirect registers: audio format/capability fields, sink metadata, multichannel routing, IEC 60958 channel-status override controls, LPIB snapshots, hot-plug/audio enable status, and related interrupt status bits.
- All masks are 32-bit values with an `L` suffix, and all shifts are small hexadecimal constants. Consumers are expected to combine each mask with its matching shift and register name.
- The repeated endpoint blocks are position- and name-sensitive. A macro prefix mismatch, missing field, or divergent mask in one endpoint block would create subtle endpoint-specific behavior differences while still compiling.

## Dependencies

- Depends on preprocessor inclusion by DCN 3.0.1 display code. Visible include users include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`.
- Depends on companion address/index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; this chunk supplies bit positions, while the offset header supplies `mmAZF0ENDPOINTn_AZALIA_F0_CODEC_ENDPOINT_INDEX`, `mmAZF0ENDPOINTn_AZALIA_F0_CODEC_ENDPOINT_DATA`, and `ixAZF0ENDPOINTn_*` indices.
- Depends on AMD register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, or similar macros that concatenate register and field names to find the corresponding `__SHIFT` and `_MASK` constants.
- Semantic dependencies come from HD Audio/Azalia and display-audio hardware contracts: HDMI/DP audio descriptors, speaker/channel allocation, HBR capability, sink info, IEC 60958 channel status, unsolicited responses, and LPIB reporting.

## Risks

- Boundary risk: the requested range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` and ends in the middle of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`. A merged report must not treat either boundary as a full register-group boundary.
- Generated-header drift is the main maintenance risk. If one endpoint's copy differs from the others unintentionally, endpoint-specific audio behavior can diverge without compiler diagnostics.
- Macro names are the ABI for field helpers. Renaming a register or field, changing the endpoint prefix, or altering `__SHIFT`/`_MASK` suffix spelling can break compile-time concatenation in helper macros.
- Mask/shift mismatches are silent at compile time. A wrong mask or shift can corrupt adjacent hardware bits, especially in packed registers such as converter format, multichannel enable, response configuration default, and channel-status override registers.
- Some field names include `MASK` as the hardware field name, producing macro names such as `AUDIO_ENABLED_MASK_MASK`. This is valid in the generated convention but easy for humans or scripts to misread as duplicate suffix noise.
- Direct users of this exact endpoint-prefixed macro set were not visible in the quick source search under display/amdgpu C files; usage may be through generated tables, indirect macro expansion, or code outside the searched paths.

## Unresolved Cross-Chunk References

- Lines before 47201 contain the start of endpoint0 and the missing first two shift macros for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`.
- Lines after 49570 contain the remaining masks for `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`, the rest of endpoint4, and likely later endpoint blocks.
- The full include guard, generator provenance, and any file-level comments are outside this chunk.
- The matching endpoint address/index definitions and any table that maps logical audio instances to `AZF0ENDPOINTn` prefixes are outside this chunk in companion headers and driver code.
- Actual runtime register access paths for these exact endpoint-prefixed DCN 3.0.1 fields are not shown in this chunk; confirming all consumers requires cross-referencing the offset header, register helper macros, and DCN audio/display initialization paths in adjacent chunks.

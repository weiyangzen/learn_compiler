# Chunk Research: chunk_841f58b05c0c_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 54499-56868

## Scope

This chunk is a generated-style section of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for High Definition Audio/Azalia codec endpoint register fields, using paired bit-position (`__SHIFT`) and field-mask (`_MASK`) macros consumed by AMDGPU display/audio register access code.

There are no functions, structs, enums, storage definitions, branches, includes, or compile-time conditionals in this range. The range contains 2,050 `#define` lines: 1,024 shift definitions and 1,026 mask definitions. The imbalance is explained by chunk boundaries: line 54499 starts after two endpoint 0 pin-capability shift macros already appeared in the previous chunk, while line 56868 ends after a complete endpoint 4 `SINK_INFO2` shift/mask pair and before later endpoint 4 sink/control registers.

The range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`, completes the remainder of endpoint 0, covers full endpoint blocks for endpoints 1, 2, and 3, and begins endpoint 4 through `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO2`.

## APIs And Data Defined

The public API exposed here is the macro naming convention:

- `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a memory-mapped Azalia endpoint register.
- `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>_MASK`: mask for the same field before extraction or insertion.

Endpoint coverage in this chunk:

- `AZF0ENDPOINT0`: partial endpoint 0 pin capability tail and the remaining endpoint 0 control/status macros.
- `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, `AZF0ENDPOINT3`: complete repeated endpoint blocks.
- `AZF0ENDPOINT4`: beginning of the endpoint 4 block through `CODEC_PIN_CONTROL_SINK_INFO2`.

Major register families visible for the endpoint blocks:

- Converter audio widget capabilities: channel capability, input/output amplifier presence, amplifier override, stripe support, processing widget, unsolicited response capability, connection list, digital flag, power control, left/right swap, delay, and widget type.
- Converter format/control fields: sample base rate, channel count, bits per sample, divisor/multiplier, stream ID, channel ID, digital converter enable/V/AES flags, content protection, category code, pre-emphasis, copyright, professional mode, non-audio, keep-alive, and V-bit forced value.
- Converter supported stream metadata: PCM support, supported size/rates, stripe control, ramp rate, GTC embedding, GTC delta, minimum, and maximum counters.
- Pin widget capabilities and pin capabilities: audio channel capabilities, amplifier features, unsolicited response, connection list, digital/power/LR swap/type metadata, impedance sense, trigger requirement, jack detection, headphone drive, output/input capabilities, balanced pins, HDMI/DP flags, VREF control, and EAPD capability.
- Pin control fields: unsolicited response tag/enable, pin sense impedance, widget output enable, speaker/channel allocation, HDMI/DP connection flags, extra connection info, LFE playback level, level shift, and down-mix inhibit.
- Audio descriptor tables 0-13: max channels, supported frequencies, descriptor byte 2, and, for descriptor 0, stereo-supported frequencies.
- Multichannel controls: enable/mute/channel-id groups for channel pairs 01, 23, 45, and 67, plus the second multichannel enable register for 89, 1011, 1213, and 1415.
- Sink and timing metadata: video/audio lip-sync values, HBR capability/enable, sink manufacturer/product IDs, sink description length, port IDs, and packed sink description bytes.
- Endpoint hotplug, unsolicited-response force, default configuration, channel-status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed flag, wireless display identification, remote keepalive, audio-enable status, and enabled/disabled/format-changed interrupt status fields for endpoints completed in this chunk.

The endpoint blocks are highly regular. Endpoint 1, 2, and 3 each contribute 470 macro definitions in this range. Endpoint 0 contributes 352 macros because the chunk starts after part of its pin capability table. Endpoint 4 contributes 288 macros because the chunk stops before its sink-description tail and later endpoint control/status registers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish endpoint 0 pin capability metadata.
2. Define endpoint 0 pin controls, descriptors, multichannel controls, sink/hotplug/configuration/status, channel status override, LPIB, format, wireless display, keepalive, and interrupt status fields.
3. Repeat the full converter, pin, descriptor, multichannel, sink, hotplug, configuration, override, LPIB, format, keepalive, and interrupt-status set for endpoints 1, 2, and 3.
4. Start endpoint 4 with converter and pin metadata/control fields, descriptors, multichannel controls, lip-sync, HBR, and sink info 0-2.

Actual sequencing, polling, locking, interrupt handling, codec verb behavior, and MMIO read/modify/write operations live in consumer code that includes this generated header. This chunk only provides bit layout constants.

## State And Data Effects

This chunk has no direct side effects. It does not access MMIO, allocate memory, mutate driver state, or interact with locks.

The macros indirectly affect hardware state when used by register helper code. A wrong shift or mask would cause consumers to program or read the wrong field in Azalia endpoint registers. The state surface includes:

- HDMI/DP audio endpoint capability reporting.
- Converter stream format, stream/channel IDs, digital converter settings, content protection, category code, V-bit/AES metadata, and keep-alive behavior.
- Pin output enablement, speaker/channel allocation, endpoint connection type, HBR enablement, and sink metadata exposure.
- Multichannel enable/mute/channel mapping for up to eight or sixteen audio channels depending on register family.
- Hot-plug audio-enabled state and unsolicited response generation.
- Channel-status override bytes used to populate IEC/AES channel-status information.
- LPIB snapshot state, audio coding type, format-change state, wireless display identification, remote keepalive, and endpoint interrupt status/ack fields.

Several fields are state-sensitive even though the header does not encode access type:

- Interrupt status/ack fields may be sticky or write-one-to-clear in hardware.
- Hotplug and audio-enabled fields can affect endpoint availability observed by the audio stack.
- Stream ID, channel ID, multichannel mapping, and format fields must match the active audio stream programmed elsewhere.
- Sink description, manufacturer/product ID, and port ID fields represent external display/audio sink metadata and must be packed consistently with EDID/ELD-style consumer logic.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, supplies register addresses for these field definitions. This shift/mask header is not sufficient for MMIO access on its own.
- AMDGPU display and audio register helper macros depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names when building field descriptors or doing `REG_GET`/`REG_UPDATE` style operations.
- DCN 3.1.2 display audio code depends on these endpoint-specific names matching the corresponding Azalia endpoint address blocks.
- The Linux HDA/HDMI audio integration indirectly depends on this register layout through AMDGPU's display audio programming, especially converter format, channel allocation, ELD/sink metadata, and unsolicited/hotplug state.
- Hardware register database generation is an external dependency. This file shows generated constants but not the source schema, access permissions, reset values, or silicon errata.

## Risks And Invariants

- Boundary risk: the range starts at line 54499 inside `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`. The `IMPEDANCE_SENSE_CAPABLE__SHIFT` and `TRIGGER_REQUIRED__SHIFT` lines for endpoint 0 are before this chunk, while the corresponding masks are inside this chunk.
- Boundary risk: the range ends at `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO2`. Endpoint 4 sink info 3-8, hotplug control, unsolicited response force, default configuration, multichannel mode, channel-status override, LPIB, format, wireless display, keepalive, and interrupt-status fields continue after this chunk.
- For complete field definitions, each `__SHIFT` should have a matching `_MASK` with the same register and field stem. The observed chunk-level shift/mask imbalance is expected from the split endpoint 0 table, not necessarily a defect.
- Masks must stay aligned with shifts. Multi-bit fields such as sample format, stream/channel IDs, descriptor bytes, channel allocation, speaker allocation, sink description bytes, port IDs, and channel-status override bytes are particularly sensitive to width or offset mistakes.
- The endpoint blocks are repeated and visually similar. A copy or generation defect could affect only one endpoint while the others remain correct.
- The macro namespace is global after inclusion. Mixing incompatible ASIC register headers or offset tables can bind correct-looking field names to the wrong register layout.
- This header does not identify read-only, write-only, self-clearing, or write-one-to-clear fields. Consumer code must derive access semantics from hardware documentation or existing driver conventions.
- Audio endpoint programming is coupled to display-link state. Correct masks here can still be unsafe if consumer code programs the fields before link/sink discovery is stable or after an endpoint is powered down.

## Unresolved Cross-Chunk References

- File-level license, include guards, earlier register families, and the beginning of endpoint 0 are before this range.
- The first part of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` is in the previous chunk, including at least the first two shift definitions for endpoint 0 pin capabilities.
- Endpoint 4 continues after this range with the rest of the sink information and the later control/status registers.
- Endpoint blocks outside 0-4 are outside this range; this chunk alone cannot confirm how many total Azalia endpoint instances exist in the file or whether later endpoint layouts remain identical.
- Offset definitions for all visible registers are in the matching DCN 3.1.2 offset header, not in this chunk.
- Actual register programming flows, interrupt handlers, hotplug sequencing, ELD/sink-info population, stream allocation, locking, and error handling are implemented in consumer driver code and hardware documentation, not in this macro-only slice.

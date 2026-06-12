# Chunk Research: chunk_28d1bdce242a_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 59216-60782

## Scope

This chunk is the final macro-only section of the DCN 3.1.2 shift/mask header. It defines generated C preprocessor constants for Azalia F0 codec input endpoint register fields. There are no functions, structs, enums, variables, include directives, or executable statements in this range.

The chunk starts in the middle of the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` register field definitions. It then completes endpoint 1's input status/infoframe field macros, defines the full repeated field set for input endpoints 2 through 7, and closes the file with `#endif`.

## APIs And Data Defined

- The public API is the generated macro namespace. Each field is exposed as `AZF0INPUTENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT` and/or `AZF0INPUTENDPOINT<N>_<REGISTER>__<FIELD>_MASK`.
- Endpoint 1 coverage is partial in this chunk: the visible lines include `CHANNEL_LAYOUT`, unsolicited-response enable bits for input activity and channel-status/infoframe changes, the corresponding masks, and the `INPUT_PIN_CONTROL_INFOFRAME` fields `CHANNEL_COUNT`, `CHANNEL_ALLOCATION`, `INFOFRAME_BYTE_5`, and `INFOFRAME_VALID`.
- Endpoints 2 through 7 each define the same generated register-field families for `azf0inputendpoint<N>_inputendpointind`:
  - Input converter audio widget capability fields: channel capability, amplifier presence/override, format override, stripe, processing widget, unsolicited response capability, connection list, digital, power control, LR swap, widget delay, and widget type.
  - Input converter format/control fields: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, digital converter bits, channel status bits, and keepalive.
  - Input converter capability fields for supported stream formats and supported sample sizes/rates.
  - Input pin audio widget and pin capability fields: impedance sense, trigger requirement, jack detect, headphone drive, output/input capability, balanced I/O, HDMI, VREF control, EAPD, and DP capability.
  - Input pin control fields for unsolicited response configuration, pin sense response, widget input enable, multichannel enable/mute/channel IDs for channels 0-7, HBR capability/enable, channel allocation, hot-plug clock/audio control, forced unsolicited response payload, configuration default, LPIB snapshot/control, LPIB value, LPIB timer snapshot, input status control, and audio infoframe fields.
- The chunk contains 1,407 visible `#define` entries: 15 for endpoint 1 and 232 each for endpoints 2 through 7.

## Control Flow

There is no C control flow in this chunk. Runtime control flow is indirect: AMDGPU display/audio code includes this header and chooses these masks and shifts when composing MMIO register values, extracting status fields, or acknowledging/forcing hardware events.

The implied hardware control paths are:

- Audio input stream setup uses converter format fields to select channel count, sample size, base rate, divisor/multiple, and stream type, then maps channel and stream IDs.
- Digital converter setup uses `DIGEN`, validity/configuration, pre-emphasis/copy/non-audio/professional/level/channel-status bits, and `KEEPALIVE`.
- Capability discovery paths read widget, pin, stream-format, and size/rate capability fields to determine what each Azalia input endpoint advertises.
- Pin-control paths enable input widgets, configure unsolicited responses, inspect pin sense and presence state, set or force unsolicited response payloads, and control hot-plug/audio gating state.
- Multichannel paths pack enable, mute, and channel ID fields for channels 0-3 in `MULTICHANNEL_ENABLE` and channels 4-7 in `MULTICHANNEL_ENABLE2`.
- HBR, channel-allocation, configuration-default, status-control, and infoframe paths expose HDMI/DP audio metadata and status visible through the codec input pin controls.
- LPIB paths expose snapshot lock, cyclic wrap count, current LPIB, and timer snapshot fields used for audio buffer position tracking.

## State And Data Effects

- The chunk itself creates no runtime state and has no side effects beyond defining preprocessor names.
- The macros describe mutable MMIO register state for Azalia F0 codec input endpoints. Writes through consumers can enable inputs, configure stream format and channel mapping, toggle digital converter behavior, set unsolicited response behavior, adjust hot-plug/audio enable state, program multichannel layout, and force unsolicited responses.
- Several fields are status/readback-like by name: audio/pin/widget capability fields, supported formats/rates, pin sense `IMPEDANCE_SENSE` and `PRESENCE_DETECT`, HBR capability, hot-plug `CLOCK_ON_STATE`/`AUDIO_ENABLED`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, input activity, channel layout, and infoframe validity.
- Several fields are command/configuration-like by name: unsolicited response enable/tag, widget `IN_ENABLE`, multichannel enable/mute/channel IDs, HBR enable, channel allocation, hot-plug clock gating disable, forced unsolicited response payload/force bit, LPIB snapshot lock, and digital converter enable/configuration bits.
- Many registers pack multiple unrelated fields into a 32-bit word. Consumers must preserve unrelated or reserved bits during read-modify-write operations.
- Full-width masks such as `STREAM_FORMATS_MASK`, `LPIB_MASK`, and `LPIB_TIMER_SNAPSHOT_MASK` cover all 32 bits and should be treated as whole-register values rather than subfields that can be combined with adjacent fields.

## Dependencies

- This file only supplies field positions and masks. Register addresses and address-block instance mappings are expected in companion generated DCN 3.1.2 register offset/header files.
- Consumers depend on AMDGPU/DC register helpers that combine values with the matching `SHIFT` and `MASK` constants before MMIO reads/writes.
- Correct use depends on preserving the endpoint instance in the macro prefix. Endpoint 2 through 7 definitions are structurally identical but refer to different Azalia input endpoint address blocks.
- Legal values for multi-bit fields are not defined here. Fields such as `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `CHANNEL_ALLOCATION`, `VREF_CONTROL`, `TYPE`, `CONNECTION_TYPE`, `DEFAULT_DEVICE`, `LOCATION`, and `PORT_CONNECTIVITY` require the Azalia/HDA and ASIC register specifications or higher-level driver enums.
- Hardware sequencing is outside this chunk. The header does not state when software may safely toggle stream format, hot-plug/audio enable, unsolicited response force, LPIB snapshot lock, or multichannel enable fields.

## Risks And Invariants

- Boundary risk: line 59216 starts after `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_ACTIVITY__SHIFT` and after all earlier endpoint 1 register groups. A complete endpoint 1 summary must merge this chunk with the preceding chunk.
- Endpoint repetition is high-risk for generated copy/paste or merge mistakes. Endpoints 2 through 7 must keep identical field names, shifts, and masks except for the endpoint number in the prefix.
- Mask/shift pairs must remain numerically consistent. A correct-looking macro name with an incorrect bit position can silently corrupt audio stream setup, pin status handling, hot-plug behavior, or channel layout reporting.
- Action-like fields in shared registers require careful write semantics. For example, forcing unsolicited responses or taking LPIB snapshots should not accidentally change adjacent payload, wrap-count, or enable bits.
- Status fields can be stale or latched depending on hardware semantics not visible here. Consumers should not infer polling or clear behavior from the mask names alone.
- Full-width masks and high-bit masks use `L` suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`; callers should use unsigned-compatible register types to avoid sign-extension surprises in local arithmetic.
- The chunk ends with the file's `#endif`; accidental insertion after this line would fall outside the include guard.

## Unresolved Cross-Chunk References

- The beginning of endpoint 1's `INPUT_STATUS_CONTROL` register and all earlier endpoint 1 converter/pin control definitions are in the previous chunk.
- Companion offset/address headers are required to bind the `AZF0INPUTENDPOINT<N>` field macros to actual MMIO register addresses.
- Runtime users are outside this macro-only chunk; this range does not show which driver paths program endpoints 2 through 7, how endpoint availability is discovered, or how HDMI/DP audio routing maps display links to these endpoint instances.
- The file-level include guard name and all earlier DCN 3.1.2 register-field families are outside this range, though the final `#endif` confirms this is the file tail.

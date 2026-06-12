# Chunk Research: chunk_9af4c547fc52_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 34416-35366

## Scope

This chunk is the final segment of the generated DCN 3.0.3 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage, or executable statements.

The requested range starts inside `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, covers the remainder of input endpoint 4, complete input endpoint 5 and 6 blocks, complete input endpoint 7 blocks, and ends with the file's closing `#endif` for `_dcn_3_0_3_SH_MASK_HEADER`.

## APIs And Data Defined

The exported API is a flat macro namespace used by AMD display/audio register-access code:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask inside the 32-bit register.

Visible register groups are all Azalia/HDA function 0 input endpoint definitions:

- `AZF0INPUTENDPOINT4_*`: tail of input pin audio-widget capability definitions, then pin capabilities, unsolicited response control, input pin sense response, widget input enable, multichannel enable registers for channels 0-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response payload, default configuration response, LPIB snapshot/LPIB/timer snapshot, input status, and audio infoframe fields.
- `AZF0INPUTENDPOINT5_*`, `AZF0INPUTENDPOINT6_*`, and `AZF0INPUTENDPOINT7_*`: full repeated endpoint blocks, each adding input converter capability/control fields before the same input pin controls.
- Input converter fields include audio widget capabilities, converter format packing, channel/stream ID, digital converter control bits, supported stream formats, and supported size/rate bitmaps.
- Pin parameter fields describe HDA pin widget and pin capabilities such as digital/audio type, power control, connection list, unsolicited response capability, HDMI/DP, EAPD, VREF control, jack detect, input/output capability, and impedance/presence sense.
- Pin control fields define channel muting/enabling and channel IDs, HBR mode, channel allocation, hot-plug audio-enable state, unsolicited response force, configuration-default response nibbles, link position-in-buffer snapshots, input activity/status interrupt enables, and HDMI-style infoframe fields.

The macros are data definitions for bit layout only. Register addresses are not defined here; they are expected to come from the companion DCN 3.0.3 address header.

## Control Flow

There is no runtime control flow in this chunk. The implied external control flow is:

1. Consumer code selects an endpoint instance and register address from a companion address-definition header.
2. It uses the matching `__SHIFT` and `_MASK` constants from this header to pack a register value or extract a field from a register readback.
3. It performs MMIO or indirect endpoint register access through AMDGPU display/audio helpers outside this file.

The repeated endpoint 5-7 blocks indicate that callers can apply the same audio endpoint programming sequence per endpoint instance: configure converter format and stream/channel IDs, set digital converter/HBR behavior, set pin controls and unsolicited response policy, then read status/sense/LPIB/infoframe state as needed.

## State And Data Effects

This header creates no software state and has no direct side effects. The state surfaces represented by the macros are hardware register fields:

- Audio stream format state: number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Stream routing state: channel ID and stream ID fields for each input converter.
- Digital converter state: `DIGEN`, validity/configuration/preemphasis/copy/non-audio/professional/level bits, category code, and keepalive.
- Pin capability and presence state: impedance sense, presence detect, jack detect, HDMI/DP flags, VREF, EAPD, and input/output capability.
- Multichannel state: per-channel-pair enable, mute, and channel ID fields across `MULTICHANNEL_ENABLE` and `MULTICHANNEL_ENABLE2`.
- Interrupt/notification state: unsolicited response tag/enable, force payload, input activity unsolicited-response enables, and infoframe-change unsolicited-response enable.
- Playback/capture progress state: LPIB snapshot lock, cyclic buffer wrap count, LPIB value, and LPIB timer snapshot.
- Hot-plug/audio state: clock gating disable, clock-on state, and audio-enabled bit.

Access type, reset value, valid enumerations, and write-one-to-clear semantics are not encoded by these macros.

## Dependencies

The chunk depends on naming and generation consistency with the rest of the AMD DCN 3.0.3 register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_d.h` or a similarly named companion address header provides `mm...` addresses for the registers whose field masks are defined here.
- AMD display/audio register helper macros and functions outside this file consume the shift/mask names for register read/modify/write operations.
- Adjacent chunks of this same file define earlier Azalia controller, stream, endpoint, and endpoint 4 input-converter fields.
- Hardware documentation or generated register databases provide the missing semantic contract: access permissions, reset values, legal field values, and endpoint instance topology.

No external kernel symbols, libraries, or callable APIs are declared in the requested range.

## Risks And Invariants

- The chunk boundary is not a semantic boundary. Lines 34413-34415, immediately before the requested range, define the first three shifts for `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; this chunk includes later shifts and all masks for that same register.
- Endpoint prefixes are part of the API contract. `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` are structurally repeated but must not be collapsed unless the consumer deliberately indexes endpoint instances through a verified register table.
- Each `_MASK` must match its corresponding `__SHIFT` and field width. A one-bit mismatch can corrupt neighboring MMIO fields during packed writes.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and `L`-suffixed literals rely on normal kernel C integer handling; misuse in non-kernel tooling can introduce signedness or width surprises.
- Several fields are likely side-effect sensitive when written: unsolicited response force, hot-plug control, clock gating disable, HBR enable, multichannel mute/enable, LPIB snapshot lock, and interrupt enable fields.
- This generated header provides no value range checking. Consumers must ensure values are shifted and masked correctly before writes.
- The closing `#endif` at line 35366 means this chunk terminates the header guard; any missing or extra definitions after endpoint 7 would require regeneration of the source, not just local editing.

## Unresolved Cross-Chunk References

- The first three `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift macros are before this chunk.
- Earlier chunks are needed for input endpoints 0-3 and the input-converter portion of endpoint 4.
- Register addresses for these fields are outside this `*_sh_mask.h` file in the companion DCN 3.0.3 address header.
- Consumer code that determines endpoint ordering, indirect-register indexing, and audio programming sequences is outside the requested range.
- Reset values, read/write permissions, write-one-to-clear behavior, and legal enum values are not visible in this chunk and must be resolved from hardware docs, generated register metadata, or AMD display/audio driver consumers.

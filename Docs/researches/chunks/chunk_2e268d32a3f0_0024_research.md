# Chunk Research: chunk_2e268d32a3f0_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 57540-59907

## Scope

This chunk is generated AMD DCE 12.0 register bitfield metadata for Azalia function 0 endpoint-indirect audio blocks. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, variables, inline helpers, include directives, or executable statements.

The range starts at the tail of `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`, where only the final `AUDIO_FORMAT_CHANGED_TYPE__SHIFT` and the three mask constants are visible. It then contains complete endpoint-indirect blocks for `azf0endpoint1_endpointind` through `azf0endpoint4_endpointind`, and ends inside the early part of `azf0endpoint5_endpointind` at the shift constants for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.

## APIs

The exposed API surface is a macro namespace consumed by low-level AMDGPU display/audio register access code. Each register field generally has:

- A `...__FIELD__SHIFT` macro naming the bit offset.
- A `...__FIELD_MASK` macro naming the already-shifted bit mask.

The visible macro prefixes are:

- `AZF0ENDPOINT0_*`: only the ending constants for audio format changed interrupt status.
- `AZF0ENDPOINT1_*`, `AZF0ENDPOINT2_*`, `AZF0ENDPOINT3_*`, and `AZF0ENDPOINT4_*`: complete repeated endpoint blocks.
- `AZF0ENDPOINT5_*`: a partial endpoint block, from converter capability fields through the start of pin audio descriptor 0.

For each complete endpoint block, the register families include:

- Converter parameter/control fields: audio widget capabilities, converter format, channel/stream id, digital converter, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin parameter/control fields: pin audio widget capabilities, pin capabilities, unsolicited response, response pin sense, widget output enable, channel/speaker allocation, audio descriptors 0 through 13, multichannel enable, lipsync response, HBR response, sink info 0 through 8, hot plug control, forced unsolicited response, default configuration response, multichannel enable 2, and multichannel mode.
- IEC 60958 channel status override fields: `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`.
- Pin status/control fields: association info, digital output status, LPIB snapshot/control values, coding type, format change status/ack/reason/response, wireless display identification, remote keepalive, audio enable status, and enabled/disabled/format-changed interrupt status.

The endpoint 5 portion repeats the same generated pattern but is incomplete in this chunk. It includes converter fields, pin capability fields, unsolicited response/pin sense/widget output/channel speaker fields, and only the shift-side constants for `CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the generated header:

- Line 57540 continues a register section opened before this chunk.
- Lines 57546, 58090, 58634, 59178, and 59722 begin endpoint address-block comment sections.
- Endpoint 1 through endpoint 4 blocks are structurally identical, each listing the same register-field families under a different endpoint number.
- The range ends before endpoint 5's `AUDIO_DESCRIPTOR0` mask constants and the remaining endpoint 5 register families.

Any runtime behavior comes from consumers that include this header and use the constants while reading, writing, masking, or composing hardware register values. This header itself performs no validation and emits no code.

## State and Data Model

The "state" represented here is hardware register layout, encoded as compile-time integer constants. The macros model fixed bit positions in 32-bit Azalia/HD-audio-related DCE registers.

Important field groups visible in this range include:

- Audio format and stream selection fields such as number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel id, and stream id.
- Digital converter and IEC 60958 channel-status bits such as `DIGEN`, validity/configuration/pre-emphasis/copy/non-audio/professional flags, category code, keepalive, sampling frequency, word length, source number, CGMS-A, and per-channel numbers.
- HDMI/DisplayPort sink and pin metadata, including speaker allocation, channel allocation, HDMI/DP connection bits, extra connection info, LFE playback level, level shift, downmix inhibit, manufacturer/product ids, port ids, sink description bytes, hot-plug controls, remote keepalive, wireless display identification, and digital output active status.
- Multichannel controls that pack enable, mute, and channel id fields for channel pairs or individual odd channels.
- Timing/accounting fields such as GTC counter deltas, LPIB snapshot lock/wrap count, LPIB value, and LPIB timer snapshot.
- Interrupt/status fields for audio enabled, audio disabled, and audio format changed events, each using flag/mask/type style fields.

The constants are already shifted masks, not widths. Callers are expected to combine masks with shifts themselves or through separate local helper macros elsewhere. Since these are textual constants, the compiler does not know whether a field is read-only, write-only, write-one-to-clear, sticky, or endpoint-specific.

## Dependencies

Direct dependencies inside this chunk are limited to the C preprocessor and integer constant expressions. The chunk references no types, functions, enums, or symbols defined elsewhere.

Practical use depends on register address definitions from adjacent generated DCE 12.0 headers and on AMDGPU/DCE register access helpers outside this file. This chunk only defines the bit layout for named registers; it does not define the register addresses, endpoint selection mechanism, read/write helpers, or higher-level HDMI/DP audio policy that interprets these fields.

The repeated endpoint numbering implies coordination with neighboring chunks:

- Endpoint 0's block begins before this range.
- Endpoint 5 continues after this range.
- Later endpoint blocks, if present, are outside this range.

## Risks and Edge Cases

- The requested range begins mid-register. For `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`, the first two shift constants and the section comment are outside the chunk, so this range alone cannot describe the full endpoint 0 layout.
- The requested range ends mid-register. `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` has its shift constants here, but its mask constants begin immediately after line 59907. Consumers need both halves for normal field extraction/composition.
- The endpoint blocks are highly repetitive. Manual edits or generated drift in one endpoint can be easy to miss because endpoint 1 through endpoint 4 should match structurally while differing only in endpoint number.
- Mask/shift mistakes are hardware ABI bugs. A bad value can silently target the wrong field, causing wrong audio format reporting, bad HDMI/DP speaker/sink metadata, missed unsolicited responses, incorrect interrupt handling, or incorrect channel-status bits.
- Many fields are status or interrupt related (`FLAG`, `MASK`, `TYPE`, `FORMAT_CHANGED`, `HOT_PLUG`, `OUTPUT_ACTIVE`). The header does not encode access semantics, so call sites must know whether reading, writing, acknowledging, or clearing a field is valid.
- Some macro names include both a field named `MASK` and the mask suffix, for example `...__AUDIO_FORMAT_CHANGED_MASK_MASK`. This is generated but visually awkward and easy to misuse in manual code.
- All constants use `L`-suffixed integer literals. In normal register code they fit in 32 bits, but callers still rely on C integer conversion rules at the use site.

## Unresolved Cross-Chunk References

- Lines 57537-57539, immediately before this range, define the comment and first two shift constants for `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`.
- Lines 59908-59911, immediately after this range, define the missing mask constants for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.
- The rest of endpoint 5, including audio descriptors 1 through 13 and the later pin/status/interrupt families, is after this range.
- Register address macros and any helper APIs that pair these shift/mask constants with actual MMIO register addresses are outside this chunk.
- Runtime consumers that interpret these fields in display/audio initialization, hotplug, HDMI/DP audio, interrupt handling, or LPIB/GTC timing code are outside this chunk.

# Chunk Research: chunk_d0265d3c832c_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 49862-52234

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for bit-field shifts and masks in Azalia function-0 endpoint register blocks. There are no functions, structs, executable statements, inline helpers, or conditional preprocessor branches in the requested range.

The range starts in the middle of endpoint3 pin-control definitions and continues through full endpoint4, endpoint5, endpoint6 blocks, then into endpoint7. It ends at `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT__LPIB_TIMER_SNAPSHOT__SHIFT`, before that endpoint block completes.

## APIs And Data Defined

The public API of this chunk is a large set of preprocessor names used by AMD display/audio register access code. Each register field is represented as a pair of constants:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the unshifted 32-bit register mask with an `L` suffix.

The visible definitions are grouped by endpoint prefix:

- `AZF0ENDPOINT3_`: 204 definitions, beginning with the tail of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` and covering sink info, hot-plug, unsolicited response force, configuration default, multichannel mode/enable2, IEC 60958 channel-status override registers, LPIB/status fields, coding type, format change, wireless-display identification, remote keepalive, and audio interrupt status.
- `AZF0ENDPOINT4_`, `AZF0ENDPOINT5_`, `AZF0ENDPOINT6_`: 470 definitions each, each containing the same full register pattern for converter parameters/controls, pin parameters/controls, audio descriptors 0-13, multichannel controls, sink metadata, hot-plug and unsolicited-response controls, channel-status overrides, LPIB/status fields, remote keepalive, and audio enable/interrupt status.
- `AZF0ENDPOINT7_`: 433 definitions, covering the full converter and pin-control pattern through `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`, with later endpoint7 status/control definitions continuing after this chunk.

Important register groups visible in the chunk include:

- Converter capability/control fields: audio widget capabilities, converter format, stream/channel IDs, digital converter status, supported stream formats, size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin capability/control fields: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, audio descriptors, multichannel enable modes, lipsync, HBR, sink info, hot-plug control, configuration default, and digital output status.
- HDMI/DP audio metadata fields: manufacturer/product IDs, sink descriptions, port IDs, IEC 60958 channel-status override fields, coding type, format-change reason/response, wireless display identification, and remote keepalive.
- Runtime status/interrupt fields: audio enable status, enabled/disabled/format-changed interrupt flags, interrupt masks, and interrupt type fields.

## Control Flow

There is no local control flow. These macros are consumed by other code at compile time when building register values or decoding MMIO/register-indirect reads.

The implied runtime flow is outside this chunk:

1. Driver code selects an Azalia endpoint index/data MMIO pair, using offset macros from sibling generated headers.
2. It reads or writes an indexed Azalia codec register for endpoint3 through endpoint7.
3. It applies the `__SHIFT` and `_MASK` constants from this file through register helper macros or manual bit operations.
4. The hardware register value controls or reports display audio capabilities, sink metadata, stream format, interrupt state, or channel-status override behavior.

## State And Data Effects

The chunk itself owns no storage and mutates no state. Its values affect hardware state indirectly when included by code that writes Azalia endpoint registers.

State represented by these constants includes:

- Audio stream/converter configuration: format, stream/channel IDs, digital converter enable/status bits, GTC embedding, and timing deltas.
- Pin and sink state: presence/pin sense, widget control, speaker/channel layout, ELD-like sink info fields, lipsync values, HBR capability/enable bits, hot-plug audio enable state, and configuration-default pin metadata.
- Channel mapping and IEC 60958 channel-status state: multichannel pair/single-channel enable and mute bits, channel IDs, sampling frequency, word length, clock accuracy, CGMS-A, MPEG surround, and per-channel numbers.
- Interrupt/status state: audio enabled, disabled, and format-changed flags, masks, and type fields.
- LPIB state: snapshot lock, cyclic buffer wrap count, LPIB value, and timer snapshot value.

## Dependencies

This file depends on standard C preprocessor inclusion only. It is a generated companion to other AMD ASIC register headers, especially:

- Offset/address headers that define `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX`, `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_DATA`, and `ixAZF0ENDPOINT*_...` indexed register IDs.
- Register helper macros elsewhere in the AMD DRM tree that combine `SHIFT` and `MASK` constants for field packing/unpacking.
- Higher-level DCN/DCE audio code that knows which endpoint maps to a given display link, stream, or connector.

No include directives or type dependencies are visible in this range.

## Risks And Invariants

- Boundary integrity matters. Line 49862 starts inside endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, whose first shifts and the audio descriptor context are above this chunk. Line 52234 is inside endpoint7 `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`; the mask and the remaining endpoint7 definitions are below this chunk.
- These macros are positional generated hardware contracts. A wrong shift or mask may silently program the wrong bit field, decode status incorrectly, or disturb reserved bits in hardware registers.
- Many endpoint4, endpoint5, endpoint6, and endpoint7 blocks are near duplicates with only the endpoint number changed. Copy/generation drift between endpoints would be hard to catch by compiler diagnostics because all names remain valid macros.
- Several fields occupy high bits, including masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers should treat register values as unsigned-width hardware words to avoid sign-extension surprises on unusual build assumptions.
- The chunk defines only shifts and masks, not valid enumerated values. Callers must still know legal encodings for formats, sample rates, connection types, pin defaults, interrupt types, and channel-status values.
- Register names imply indexed Azalia endpoint access. Using these field masks with the wrong endpoint index/data pair or with non-DCN 1.0 offset headers can target the wrong hardware register despite matching field layouts.

## Unresolved Cross-Chunk References

- The beginning of endpoint3 register definitions, including the start of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, is in the previous chunk.
- The completion of endpoint7 `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` and later endpoint7 definitions are in the next chunk.
- The corresponding address/offset macros for these register names are not in this file range.
- The driver call sites that read/write these fields, and any helper macros that pack or unpack fields, are outside this chunk.
- The generator or canonical hardware register database for `dcn_1_0_sh_mask.h` is not visible here, so the source of truth for validating individual bit positions is outside the requested range.

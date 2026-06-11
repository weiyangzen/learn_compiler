## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.2 ASIC register bitfield mask/shift header. It defines C preprocessor constants for Azalia/HDA audio endpoint register fields, primarily `AZF0ENDPOINT{0..4}_...__SHIFT` and `..._MASK` pairs. The view starts mid-definition for endpoint 0 and ends truncated during endpoint 4, so this is only a partial file view.

Important visible symbol groups:

- `AZF0ENDPOINT0_*` pin-control fields: audio widget capabilities, pin capabilities, unsolicited response, pin sense, speaker/channel allocation, audio descriptors `0..13`, multichannel enables, lip sync, HBR, sink info, hot plug control, IEC 60958 channel-status overrides, LPIB snapshots, format-change status, remote keepalive, and audio enable/disable/format-change interrupt status.
- `AZF0ENDPOINT1_*`, `AZF0ENDPOINT2_*`, `AZF0ENDPOINT3_*`: repeated endpoint-specific converter and pin register bitfields.
- `AZF0ENDPOINT4_*`: same pattern begins, visible through audio descriptor/multichannel/lipsync/HBR definitions before truncation.
- Address block comments such as `// addressBlock: azf0endpoint1_endpointind` mark replicated hardware register blocks.
- Most values are 32-bit masks with `L` suffix and hex shifts, e.g. `STREAM_ID_MASK 0x000000F0L`, `AUDIO_ENABLED_MASK 0x80000000L`, full-width fields as `0xFFFFFFFFL`.

Dependencies are implicit: this header provides numeric register metadata for AMD GPU display/audio driver code that performs register reads/writes through macros or accessor helpers elsewhere. No functions, structs, includes, or executable logic are visible in this chunk.

Integration role: this file maps hardware documentation into compile-time constants. Driver code can combine a register value with `*_MASK` and `*_SHIFT` to extract or set endpoint audio fields for HDMI/DP audio, HDA codec converter setup, sink descriptors, hotplug/audio enable state, and interrupt status.

Risks and caveats:

- The file appears machine-generated or mechanically derived; manual edits risk corrupting hardware bit layouts.
- Endpoint blocks are highly repetitive but endpoint-qualified. Copy/paste mistakes across `ENDPOINT1`, `ENDPOINT2`, etc. would compile cleanly while targeting the wrong register field.
- The chunk begins and ends mid-file, so include guards, register address definitions, related macros, and complete endpoint 4 definitions are unavailable here.
- Masks like `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` depend on consumers treating values as register-width bit patterns, not signed arithmetic values.
- The field named `AUDIO_ENABLED_MASK_MASK` is awkward but visible and likely intentional due to hardware field naming; do not “clean up” names without checking generated sources.

Study notes: read this as data, not behavior. The important pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Endpoint converter fields configure stream format, channel/stream IDs, digital converter flags, supported size/rates, stripe control, ramp rate, and GTC embedding/counter deltas. Endpoint pin fields describe sink/audio capabilities, speaker allocation, HDMI/DP connection bits, multichannel routing, IEC 60958 channel-status overrides, LPIB timing snapshots, and audio-related interrupt flags.

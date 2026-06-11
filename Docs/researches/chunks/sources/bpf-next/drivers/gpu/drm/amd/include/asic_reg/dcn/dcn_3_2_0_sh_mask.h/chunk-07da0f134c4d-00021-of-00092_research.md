## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field header. It defines C preprocessor constants for bit shifts and masks, mostly for Azalia/HD-audio related codec, stream, and endpoint register fields. There are no functions, types, or executable logic in the visible code.

Important symbol groups:

- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: input pin controls for multichannel enable/mute/channel IDs, HBR capability/enable, LPIB snapshots, input activity, channel layout, infoframe fields, channel status, widget capabilities, and pin capabilities.
- `AZALIA_F2_CODEC_ROOT_PARAMETER_*` and `AZALIA_F2_CODEC_FUNCTION_*`: root/function codec parameters and controls such as vendor/device ID, revision ID, subordinate node count, power state, subsystem ID bytes, converter synchronization, reset, supported rates, stream formats, and power states.
- `AZF0STREAM0` through `AZF0STREAM15`: repeated stream-indirect fields for FIFO sizing, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, and partial `AZF0ENDPOINT3`: repeated endpoint-indirect fields for converter capabilities, converter format, channel/stream ID, digital converter status, supported formats/rates, stripe control, GTC embedding/counter deltas, pin capabilities, unsolicited responses, pin sense, widget output enable, channel/speaker allocation, audio descriptors, multichannel routing, lipsync, HBR, sink info, hot-plug control, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change interrupts, remote keepalive, and audio enable/disable/format-change interrupt status.

Dependencies are implicit: consumers need the matching register-address header and register access helpers elsewhere. The constants here are meant to be paired as `FIELD__SHIFT` and `FIELD_MASK` for packing, clearing, or extracting hardware register bitfields. The visible file itself has no includes or local helper macros.

Integration role: this is hardware ABI/binary-tooling relevant data. The masks and shifts describe the layout expected by DCN 3.2.0 display/audio hardware, so downstream AMD DRM code can program HDMI/DP audio, Azalia codec endpoints, stream latency counters, interrupt status bits, and sink/audio descriptor metadata without hard-coding raw bit positions at call sites.

Risks and cautions:

- The chunk starts mid-definition and ends mid-macro, so file-level guards, includes, earlier address blocks, and the rest of `AZF0ENDPOINT3` are not visible.
- These values are likely generated from hardware register specs; manual edits risk silent hardware programming regressions.
- Many endpoint and stream blocks are mechanically repeated. Copy/paste drift between endpoint prefixes or masks would be hard to notice by inspection.
- Masks use `L` suffixes, including high-bit values such as `0x80000000L`; code using these should prefer unsigned-width-safe handling when combining or shifting.
- Field names encode the register contract. Renaming macros can break consumers even if numeric values are unchanged.

Study notes: read this file as a register map, not normal application code. The most useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Repeated endpoint blocks indicate per-output audio endpoint instances, while repeated stream blocks expose uniform per-stream counters/control. For debugging, map a runtime register access back to the longest shared prefix, then use the corresponding mask/shift pair to decode the field.

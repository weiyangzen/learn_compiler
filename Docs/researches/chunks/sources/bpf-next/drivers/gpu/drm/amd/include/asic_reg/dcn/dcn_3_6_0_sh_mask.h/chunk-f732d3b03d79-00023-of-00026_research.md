## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6.0 register field header. It defines C preprocessor `#define` constants for register bitfield shifts and masks, mostly for Azalia/HD-audio-over-display hardware blocks. There are no functions, structs, includes, or runtime logic visible here; the file’s role is to provide hardware ABI constants consumed by lower-level register read/modify/write code elsewhere.

Important symbol groups visible:

- `AZALIA_F2_CODEC_*`: F2 codec pin, input pin, input converter, root, and function control/parameter fields. These cover audio widget capabilities, pin capabilities, converter format, stream/channel IDs, digital converter flags, supported sizes/rates, unsolicited responses, pin sense, configuration defaults, channel allocation, HBR, LPIB snapshots, infoframe/status, power state, reset, subsystem ID, and stream formats.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`: repeated descriptor field layouts with `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and sometimes `SUPPORTED_FREQUENCIES_STEREO`.
- Sink info fields: manufacturer/product IDs, sink description length, port IDs, and byte-wise sink description entries.
- CRC result blocks: `AZALIA_INPUT_CRC0/1_CHANNEL*` and `AZALIA_CRC0/1_CHANNEL*`, each exposing full 32-bit channel CRC values.
- `AZF0STREAM0` through `AZF0STREAM15`: repeated stream-indirect fields for FIFO size, latency counter reset, worst-case latency, cumulative latency, and request counts.
- `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and the start of `AZF0ENDPOINT2`: endpoint-specific copies of converter and pin controls, audio descriptors, multichannel enable, lipsync/HBR, sink info, hot plug control, unsolicited response force, IEC 60958 channel-status overrides, LPIB, coding type, format-change status, remote keepalive, audio enable/disable/format-change interrupt status, and fine-grain clock-gating repeat disable.

Dependencies are implicit: consumers need the matching register-address header and AMD register accessor macros. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, so callers can extract fields with `(reg & FIELD_MASK) >> FIELD_SHIFT` and compose writes with `(value << FIELD_SHIFT) & FIELD_MASK`.

Integration-wise, this header is part of the AMDGPU DRM DCN ASIC register description layer. The visible constants map display audio codec and endpoint behavior into stable C macros used by driver code when programming HDMI/DP audio, stream routing, sink capabilities, latency/debug counters, interrupts, and codec responses.

Risks and caveats:

- The chunk starts mid-definition and ends mid-endpoint block, so completeness cannot be verified from this view.
- These constants are hardware ABI: incorrect masks or shifts can silently program the wrong register bits.
- The file is highly repetitive and likely generated; manual edits are risky unless regenerated from the hardware source.
- Masks use `L` suffixes, including high-bit values like `0x80000000L`; consumers should treat register values as fixed-width unsigned data and avoid signed arithmetic surprises.
- Endpoint blocks are near-duplicates with endpoint-number prefixes, so copy/paste use in driver code must ensure the selected endpoint prefix matches the programmed hardware instance.

Study notes: read this as a bitfield map, not executable logic. First identify the address block comment, then the register name, then pair each `__SHIFT` with its corresponding `_MASK`. Full-register fields use shift `0x0` and mask `0xFFFFFFFFL`; small control flags are usually single-bit masks, while byte-packed fields commonly step by 8-bit shifts.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for Azalia/HDA audio endpoint and input endpoint register blocks. The visible slice starts mid-definition and ends mid-definition, so it is only a partial view of the full header.

Important visible symbol families:

- `AZF0ENDPOINT6_*` and `AZF0ENDPOINT7_*`: output endpoint/pin/converter fields for codec converter format, channel/stream IDs, digital converter control, speaker/channel allocation, sink info, LPIB snapshots, format change status, remote keepalive, audio enable/disable/format-change interrupt status, and IEC 60958 channel-status override fields.
- `AZF0INPUTENDPOINT0_*` through `AZF0INPUTENDPOINT6_*`: input endpoint converter and input pin fields, including converter format, digital converter flags, stream formats, supported rates, pin capabilities, unsolicited response, input pin sense, multichannel enable maps, HBR, channel allocation, hot-plug control, LPIB snapshots, input activity/status control, and audio infoframe fields.
- Each field generally has paired `__SHIFT` and `_MASK` macros, e.g. `...__NUMBER_OF_CHANNELS__SHIFT` with `...__NUMBER_OF_CHANNELS_MASK`.

Dependencies are implicit C preprocessor consumers in AMD DRM/DCN code. This file itself has no functions, types, includes, or executable logic in the visible chunk; it supplies ABI-relevant hardware register constants consumed by register access helpers elsewhere.

Integration role: these masks and shifts are the low-level contract between driver code and DCN 3.6 audio hardware registers. Higher-level audio/display code can compose or extract register fields using these constants instead of hard-coded bit positions. The repeated endpoint blocks suggest hardware instances expose the same register layout under different address blocks.

Risks:

- Bitfield errors are high impact: an incorrect mask or shift can silently program the wrong audio register bits.
- The macros are extremely repetitive across endpoint instances, making copy/paste or generation defects hard to spot manually.
- Several masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`; consumers must use unsigned-width-safe operations to avoid signedness surprises.
- Because the chunk begins and ends mid-file, no include guards, generation metadata, or surrounding register address definitions are visible here.

Study notes: treat this file as hardware ABI data, not business logic. When reading users, search for the exact macro prefix plus field name to understand whether a field is written, read, or only declared. For edits, prefer regenerating from the hardware register source rather than hand-editing individual masks.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `_SHIFT` and `_MASK` preprocessor constants for Azalia HD-audio endpoint register fields, primarily endpoints 3 through 7. The visible content is data-only C preprocessor metadata: no functions, structs, control flow, or runtime logic.

Important symbol families:
- `AZF0ENDPOINT{3,4,5,6,7}_...__FIELD__SHIFT`
- `AZF0ENDPOINT{3,4,5,6,7}_...__FIELD_MASK`
- Address-block comments such as `// addressBlock: azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, etc.
- Register groups include converter capabilities, converter format, channel/stream ID, digital converter status/control, stream formats, supported size/rates, stripe control, GTC embedding/counter deltas, pin capabilities, unsolicited responses, pin sense, widget control, channel speaker allocation, audio descriptors, multichannel enable/mode, IEC 60958 channel-status overrides, sink info, hot plug control, LPIB snapshots, coding type, format-changed status, wireless-display identification, remote keepalive, and audio enable/disable/format-change interrupt status.

Dependencies are implicit: consumers must combine these masks/shifts with register addresses and MMIO/register-access helpers defined elsewhere. This file likely pairs with corresponding register offset headers, but this chunk only exposes bit positions and masks, not addresses or access APIs. The constants use `L`-suffixed integer literals and assume conventional 32-bit register fields.

Integration role: these macros are ABI/binary-tooling-relevant hardware definitions. Driver code can use them to read, write, pack, or decode DCN Azalia audio endpoint registers without hardcoding bit positions. The repeated endpoint-specific prefixes allow the same register layout to be applied per hardware endpoint while keeping symbol names unique.

Risks and maintenance notes:
- The chunk starts mid-token/line (`NDPOINT3...`), so endpoint 3 context before `AUDIO_DESCRIPTOR10` is incomplete.
- The chunk ends mid-definition for endpoint 7, so that address block is incomplete in this view.
- The macros are highly repetitive; copy-generation mistakes would be hard to spot manually. Endpoint 4, 5, 6, and visible endpoint 7 definitions appear structurally identical in the shown portions.
- Mask/shift consistency is critical. A wrong bit mask can silently program the wrong hardware field, especially for high-bit fields such as `AUDIO_ENABLED_MASK 0x80000000L`, `DOWN_MIX_INHIBIT_MASK 0x80000000L`, and multichannel channel IDs using `0xF0000000L`.
- The `*_MASK_MASK` naming in interrupt status fields is awkward but intentional-looking: the field is named `AUDIO_*_MASK`, producing constants like `AUDIO_ENABLED_MASK_MASK`.

Study notes:
- `AUDIO_DESCRIPTOR0` includes an extra `SUPPORTED_FREQUENCIES_STEREO` byte at bits 24-31; descriptors 1-13 only expose max channels, supported frequencies, and descriptor byte 2.
- Multichannel enable registers pack four channel pairs or odd channels into 8-bit lanes: enable at bit 0/8/16/24, mute at 1/9/17/25, channel ID at 4/12/20/28.
- `RESPONSE_CONFIGURATION_DEFAULT` maps standard HD-audio pin configuration fields across the full 32-bit word: sequence, association, misc, color, connection type, device, location, and port connectivity.
- IEC 60958 override registers split channel-status control across several small registers, including sampling frequency, original sampling frequency, word length, CGMS-A, and per-channel numbers.
- Sink info stores manufacturer/product IDs, description length, two 32-bit port IDs, and an 18-byte description spread across `SINK_INFO4` through `SINK_INFO8`.

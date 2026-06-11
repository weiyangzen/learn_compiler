## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register field header. It defines `#define` constants for bit shifts and masks used to access Azalia/HDA audio endpoint registers in the AMD DRM display stack. The visible region covers the tail of stream debug plus repeated `azf0endpointN_endpointind` address blocks for endpoints `0` through part of `4`.

Important symbols are all macro constants with the pattern:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The covered register groups include converter controls, pin parameters, sink info, audio descriptors, multichannel routing, IEC 60958 channel-status overrides, LPIB snapshots, audio enable state, and audio interrupt status. Examples include converter format fields such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`; digital converter fields such as `DIGEN`, `NON_AUDIO`, `CC`, and `KEEPALIVE`; and pin/sink fields such as `HDMI`, `DP`, `SPEAKER_ALLOCATION`, `CHANNEL_ALLOCATION`, `MANUFACTURER_ID`, `PRODUCT_ID`, and packed description bytes.

There are no functions, structs, includes, or executable logic in this chunk. Its dependency model is preprocessor-only: other AMDGPU/DCN source files can include this header and combine these constants with register addresses from companion headers to construct register reads, writes, and field updates. The `L` suffix on masks indicates long integer constants, matching common kernel register-mask style.

Integration-wise, these macros are ABI/binary-tooling relevant because they encode hardware register layouts. Any mismatch between a field’s shift/mask and the actual DCN 3.1.5 hardware spec can cause incorrect MMIO programming, audio format misconfiguration, lost hotplug/audio events, or broken HDMI/DP audio metadata. The repeated endpoint blocks appear intentionally duplicated per hardware endpoint, so broad mechanical edits are risky.

Risks and study notes: this is a partial file view, beginning mid-token/comment and ending inside an endpoint 4 mask definition, so header guards, includes, earlier register groups, and the rest of endpoint 4 are unavailable. Treat visible endpoint `0` through `3` blocks as highly repetitive but not automatically interchangeable without checking the full generated source. When studying usage, search for exact macro prefixes like `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL` or field names such as `AUDIO_FORMAT_CHANGED_INT_STATUS` in driver code to see which fields are actively programmed versus only exposed by generated headers.

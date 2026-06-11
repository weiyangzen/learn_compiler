## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

Partial chunk from a generated register-definition header for AMD DCN 2.1 audio/DisplayPort/HDMI blocks. The visible region is dominated by `#define` pairs of `__SHIFT` and `__MASK` macros for `AZF0ENDPOINT3` through `AZF0ENDPOINT7`, covering Azalia codec converter and pin-control register fields.

**Purpose**
Defines bitfield layout constants for MMIO register packing/unpacking. The chunk is purely declarative: no functions, only symbolic offsets and masks used by driver code that reads/writes endpoint-specific audio codec registers.

**Important symbols/configuration**
Visible macro families repeat per endpoint:
- Converter capability/control: `...CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `...CONTROL_CONVERTER_FORMAT`, `...CONTROL_CHANNEL_STREAM_ID`, `...CONTROL_DIGITAL_CONVERTER`.
- Format/rate metadata: `...PARAMETER_STREAM_FORMATS`, `...PARAMETER_SUPPORTED_SIZE_RATES`, `...STRIPE_CONTROL`, `...CONTROL_RAMP_RATE`.
- Timing/GTC support: `...CONTROL_GTC_EMBEDDING`, `...GTC_COUNTER_DELTA`, `..._MIN`, `..._MAX`.
- Pin capability/control: `...PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `...PIN_PARAMETER_CAPABILITIES`, `...PIN_CONTROL_WIDGET_CONTROL`, `...PIN_CONTROL_RESPONSE_PIN_SENSE`.
- HDMI/DP audio payload metadata: `...PIN_CONTROL_CHANNEL_SPEAKER`, `...AUDIO_DESCRIPTOR0` through `...AUDIO_DESCRIPTOR13`, `...RESPONSE_LIPSYNC`, `...RESPONSE_HBR`, `...SINK_INFO0` through `...SINK_INFO8`.
- Notification/hotplug state: `...UNSOLICITED_RESPONSE`, `...UNSOLICITED_RESPONSE_FORCE`, `...HOT_PLUG_CONTROL`, `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, `...AUDIO_FORMAT_CHANGED_INT_STATUS`.
- IEC 60958 channel-status overrides: `...PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`.
- DMA/buffer tracking: `...LPIB_SNAPSHOT_CONTROL`, `...LPIB`, `...LPIB_TIMER_SNAPSHOT`.

Notable field names visible in multiple endpoints include `DIGEN`, `NON_AUDIO`, `KEEPALIVE`, `STREAM_ID`, `CHANNEL_ID`, `HDMI_CONNECTION`, `DP_CONNECTION`, `FORMAT_CHANGED`, and `REMOTE_KEEP_ALIVE_ENABLE`, which indicate the driver can control both audio transport formatting and sink/event reporting.

**Dependencies**
Depends on C preprocessor consumers elsewhere in the AMD display/audio driver stack. This header does not include helpers itself; it assumes calling code will combine these constants with register read/write helpers and endpoint register addresses from companion headers.

**Integration role**
Acts as ABI-like glue between hardware documentation/register generators and low-level driver logic. Because the same register families are replicated for endpoints 3-7 with endpoint-specific prefixes, calling code can target distinct audio endpoints while using a uniform programming model.

**Risks**
- High copy/paste or generator drift risk: the repetitive endpoint blocks make silent misgeneration hard to spot by review.
- Field misuse risk: many symbols differ only by endpoint number or minor suffix, so mixing `ENDPOINTn` macros or `SHIFT` vs `MASK` would compile cleanly but program wrong hardware bits.
- Partial-chunk caution: the chunk begins mid-definition and ends mid-symbol list, so completeness cannot be assumed from this slice alone.

**Study notes**
- Treat this as generated hardware metadata, not handwritten logic.
- Read by register family, not linearly: converter control, pin control, sink descriptors, IEC 60958 overrides, interrupt/status.
- The endpoint-prefix pattern is the main structural insight here; understanding one endpoint’s block largely explains the others in this chunk.

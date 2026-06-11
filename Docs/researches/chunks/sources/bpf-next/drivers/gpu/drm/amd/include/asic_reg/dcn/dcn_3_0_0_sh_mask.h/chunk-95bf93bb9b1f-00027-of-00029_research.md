## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated register-field definition header for AMD DCN 3.0.0 display/audio hardware. It does not contain logic; it defines `__SHIFT` and `__MASK` macros used to pack/unpack MMIO register fields for Azalia audio stream and endpoint blocks.

- Purpose:
  Exposes bitfield layout for hardware registers so driver code can read/write individual fields without hardcoding literals. The visible portion covers `azf0stream*` stream registers and `azf0endpoint*` codec/pin registers.

- Important symbols/configuration:
  `AZF0STREAM[0-15]_AZALIA_FIFO_SIZE_CONTROL_*` defines FIFO sizing and latency-support fields.
  `AZF0STREAM[0-15]_AZALIA_LATENCY_COUNTER_CONTROL_*`, `...WORSTCASE_LATENCY_COUNT_*`, `...CUMULATIVE_LATENCY_COUNT_*`, and `...CUMULATIVE_REQUEST_COUNT_*` expose stream latency telemetry/reset fields.
  `AZF0ENDPOINT[0-3]_AZALIA_F0_CODEC_CONVERTER_*` covers converter format, channel/stream ID, digital converter state, supported formats/rates, ramp rate, and GTC embedding/delta telemetry.
  `AZF0ENDPOINT[0-3]_AZALIA_F0_CODEC_PIN_*` covers pin widget capabilities, jack/pin sense, speaker/channel allocation, audio descriptors, sink info, hot-plug control, unsolicited responses, multichannel enable/mode, IEC 60958 channel-status overrides, LPIB snapshot/timer, coding type, format-change state, keepalive, and audio enable/interrupt status.
  The naming scheme is systematic: register name plus field name, with separate `__SHIFT` and `__MASK`.

- Dependencies:
  This header depends on consumer code elsewhere in the AMD DRM stack to combine these masks/shifts with register base addresses or register-offset headers. By itself it is only metadata. It also assumes C preprocessor consumers and register access helpers that follow the same naming convention.

- Integration role:
  The macros are part of the low-level ASIC programming interface for display audio. Stream macros likely feed DMA/FIFO/latency management; endpoint macros likely feed HDMI/DP audio codec programming, sink capability reporting, audio infoframe/channel-status setup, and interrupt handling.

- Risks:
  Heavy repetition across streams/endpoints makes copy/paste or generation defects hard to spot manually.
  No type safety: callers must still shift/mask correctly and use the right register width.
  Hardware-generation specificity is high; mixing these macros with another DCN version would silently program wrong bits.
  Several fields are full-width `0xFFFFFFFFL`, so misuse can overwrite entire registers.
  The chunk ends mid-definition for `AZF0ENDPOINT3`, so this is only a partial view.

- Study notes:
  Treat this as ABI-like hardware contract data, not business logic.
  Read it alongside the matching register-address header and the call sites that use `REG_SET`, `REG_UPDATE`, or equivalent AMD register helpers.
  The repeated endpoint groups suggest the same codec/pin programming model is instantiated per output endpoint.
  Stream sections are the smallest entry point for understanding runtime behavior; endpoint sections are richer and more useful for tracing HDMI/DP audio feature enablement and sink negotiation.

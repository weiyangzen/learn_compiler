## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated-style register-field header for DCE 12.0 Azalia/HD-audio hardware blocks. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, covering output endpoints (`AZF0ENDPOINT5`, `6`, `7`) and input endpoints (`AZF0INPUTENDPOINT0` to partial `3`). Its purpose is to give driver code stable symbolic names for packing/unpacking MMIO register fields without hardcoding bit positions.

Important visible symbol groups:
- Output endpoint converter and pin control families, especially for `AZF0ENDPOINT6` and `AZF0ENDPOINT7`:
  - converter capabilities/control: `...AUDIO_WIDGET_CAPABILITIES`, `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`, `...SUPPORTED_SIZE_RATES`, `...STRIPE_CONTROL`, `...GTC_EMBEDDING`
  - pin/output state: `...WIDGET_CONTROL`, `...CHANNEL_SPEAKER`, `...AUDIO_DESCRIPTOR0..13`, `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_ENABLE2`, `...MULTICHANNEL_MODE`
  - sink/reporting and hotplug: `...SINK_INFO0..8`, `...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE`, `...UNSOLICITED_RESPONSE_FORCE`, `...RESPONSE_CONFIGURATION_DEFAULT`
  - runtime/status: `...DIGITAL_OUTPUT_STATUS`, `...LPIB*`, `...CODING_TYPE`, `...FORMAT_CHANGED`, `...AUDIO_ENABLE_STATUS`, enabled/disabled/format-changed interrupt status
  - IEC 60958 channel-status override banks: `...CODEC_CS_OVERRIDE_0..8`
- Input endpoint families for `AZF0INPUTENDPOINT0..2` and partial `3`:
  - input converter capabilities/control mirror the output side
  - input pin control adds input-specific fields such as `...RESPONSE_INPUT_PIN_SENSE`, `...INPUT_STATUS_CONTROL`, and `...INFOFRAME`
  - multichannel control is split across `...MULTICHANNEL_ENABLE` and `...MULTICHANNEL_ENABLE2`

Dependencies and integration role:
- This header depends only on the C preprocessor.
- The real dependency direction is outward: low-level AMD display/audio driver code will include this file to compose register values and decode hardware responses for HDMI/DP audio endpoints.
- The repeated block structure suggests endpoint-indexed programming, where the same register layout is instantiated per endpoint.

Risks visible in this chunk:
- The file is highly repetitive and mechanically structured; manual edits would be error-prone, especially when keeping endpoint copies consistent.
- Correctness depends on pairing each `__SHIFT` with the matching `__MASK`; similar names across endpoints make copy/paste mistakes easy in consuming code.
- Some fields are full-width (`0xFFFFFFFFL`) while others are packed bitfields; callers must not assume uniform extraction logic.
- The chunk is partial and starts/ends mid-file, so any audit should avoid assuming these are the only endpoint definitions or that endpoint coverage is complete here.

Study notes:
- Read the naming convention as: register block / register name / field / accessor kind.
- Output endpoints emphasize sink description, channel speaker allocation, lip-sync/HBR, and digital-output state; input endpoints emphasize pin sense, infoframe parsing, and input activity.
- `LPIB`, `GTC_COUNTER_DELTA`, and interrupt-status macros indicate this header supports both configuration and runtime telemetry/status handling, not just static capability description.

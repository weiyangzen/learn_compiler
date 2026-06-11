## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial tail of a register-field mask header for DCN 3.0 audio input endpoint blocks. This chunk is almost entirely `#define` pairs of `__SHIFT` and `__MASK` constants for Azalia/HDMI audio codec input endpoint registers; the first visible token is truncated, so the chunk clearly starts mid-definition rather than at a logical boundary.

- **Purpose:** encode hardware bitfield layouts for `AZF0INPUTENDPOINT{0..7}` register blocks. The visible groups cover converter capabilities/formatting, pin capabilities, hot-plug and unsolicited-response control, channel routing, LPIB position counters, and audio infoframe state.
- **Important symbols/configuration:** naming is systematic: `BLOCK__FIELD__SHIFT` gives bit position and `BLOCK__FIELD_MASK` gives the field mask. Repeated register groups include:
  - `..._CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `..._CONVERTER_CONTROL_CONVERTER_FORMAT`
  - `..._CHANNEL_STREAM_ID`
  - `..._DIGITAL_CONVERTER`
  - `..._SUPPORTED_SIZE_RATES`
  - `..._PIN_PARAMETER_CAPABILITIES`
  - `..._PIN_CONTROL_MULTICHANNEL_ENABLE` and `...ENABLE2`
  - `..._RESPONSE_HBR`, `..._HOT_PLUG_CONTROL`, `..._UNSOLICITED_RESPONSE_FORCE`
  - `..._LPIB`, `..._LPIB_TIMER_SNAPSHOT`, `..._INPUT_STATUS_CONTROL`, `..._INFOFRAME`
- **Dependencies:** this header does not contain executable logic; it is consumed by low-level driver code that reads/writes MMIO or indirect endpoint registers and combines these constants with bitfield helpers. The `addressBlock:` comments indicate separate endpoint-specific register banks, but no address definitions are visible in this chunk.
- **Integration role:** binary-interface critical. These constants are the contract between the DRM AMD driver and DCN 3.0 audio hardware. Examples visible here include sample format programming (`NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_*`), stream/channel routing, HDMI/DP capability bits, HBR enablement, hot-plug audio enable, and infoframe/channel-allocation reporting.
- **Risks:** heavy repetition across endpoints 1-7 makes copy/paste or spec-sync errors hard to spot; there is no type safety or semantic validation in the macros themselves. Consumers must mask/shift correctly and choose the correct endpoint-specific macro family. Because this is a partial view, corresponding register addresses, header guard name, and any helper macros cannot be verified here.
- **Study notes:** treat this as spec-derived data, not business logic. The fastest way to read it is by pattern:
  1. identify the endpoint number,
  2. identify the register group,
  3. pair each `__SHIFT` with its `__MASK`,
  4. compare identical groups across endpoints to detect only true hardware differences. Here, the visible endpoint blocks appear structurally identical aside from the endpoint index.

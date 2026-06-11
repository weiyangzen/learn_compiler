## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Partial view of a generated AMD DCN 3.1.2 ASIC register field mask header. This chunk defines C preprocessor constants for Azalia F0 codec input endpoint register bitfields, mostly `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7`, plus the tail of endpoint 1. It ends with `#endif`, so this is the file tail.

Important symbols are all `#define` pairs following the pattern:

- `...__FIELD__SHIFT`
- `...__FIELD_MASK`

The visible address blocks are `azf0inputendpoint2_inputendpointind` through `azf0inputendpoint7_inputendpointind`. Each endpoint repeats the same register field layout for audio input converter and input pin controls.

Key register groups visible:

- `*_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`: widget capability flags such as channel capability, amplifier presence, format override, unsolicited response capability, digital, power control, LR swap, delay, and type.
- `*_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`: channel count, bits per sample, sample base divisor/multiple/rate, and stream type.
- `*_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`: channel and stream IDs.
- `*_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`: digital converter flags including `DIGEN`, validity/config/copy/non-audio/pro bits, category code `CC`, and `KEEPALIVE`.
- `*_PARAMETER_STREAM_FORMATS` and `*_SUPPORTED_SIZE_RATES`: full stream format mask and supported rate/bit capability fields.
- `*_INPUT_PIN_PARAMETER_*`: pin widget and pin capabilities, including HDMI/DP flags.
- `*_INPUT_PIN_CONTROL_*`: unsolicited response, pin sense, widget input enable, multichannel enable/mute/channel IDs, HBR capability/enable, channel allocation, hot plug control, forced unsolicited response, configuration default, LPIB snapshot/LPIB/timer snapshot, input status, and audio infoframe fields.

Dependencies are purely preprocessor-level in this visible chunk. There are no includes, functions, structs, enums, or executable logic shown. The integration role is to provide hardware register bit layout constants to AMD DRM/DCN code that reads or writes these MMIO/register fields elsewhere. The constants form part of the hardware ABI between driver code and DCN/Azalia audio blocks.

Risks and caveats:

- The file is highly repetitive and likely generated; manual edits risk desynchronizing one endpoint from the others.
- Many masks use high bits, such as `0x80000000L` and `0xF0000000L`; call sites should use unsigned-aware operations to avoid sign-extension or comparison mistakes.
- The chunk starts mid-definition with `VICE_MASK`, so endpoint 1 context is incomplete.
- The masks encode hardware layout directly; incorrect shifts or masks would cause silent register misprogramming.
- There is no type checking: all safety depends on call-site discipline when shifting, masking, and composing values.

Study notes: read these macros as a register-field dictionary, not as algorithmic code. For each hardware field, apply `value << SHIFT` and `MASK` consistently. The repeated endpoint blocks suggest endpoint index is represented in macro names rather than parameterized in C.

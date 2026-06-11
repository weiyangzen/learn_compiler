## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a register bitfield definition header for AMD DCE 12.0 display/audio hardware. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, grouped by `// addressBlock:` comments. The visible portion is dominated by Azalia/HD-audio codec programming blocks plus some legacy VGA sequencer/CRT register fields.

Purpose and structure:
- `AZF0INPUTENDPOINT{3..7}_...` groups describe repeated input-endpoint register layouts for Azalia F0 codec input converters and pins. Each endpoint exposes the same families of fields: widget capabilities, format/channel stream ID, digital converter flags, supported rates/formats, unsolicited response, pin sense, multichannel enable, HBR, channel allocation, hot-plug, LPIB snapshots, and infoframe/input-status state.
- `AZALIA_F2_...` groups describe a second codec/function block with root/function parameters, converter control, pin control, input pin control, speaker/channel allocation, audio descriptors, IEC-60958 channel-status overrides, sink info access, and CRC/result registers.
- `AUDIO_DESCRIPTOR{0..13}` and `SINK_DESCRIPTION{0..17}` are indexed descriptor payload views rather than control registers.
- `SEQxx` and `CRTxx` macros at the end switch to VGA sequencer/CRTC register bitfields, showing this header spans multiple hardware sub-blocks.

Important symbols/configuration:
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, so callers can compose or extract fields mechanically.
- Audio format/programming fields recur across blocks: `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`, `...SUPPORTED_SIZE_RATES`, `...STREAM_FORMATS`.
- HDMI/DP audio sink management is visible through `...CHANNEL_ALLOCATION`, `...INFOFRAME`, `...HBR`, `...AUDIO_DESCRIPTOR`, `...SINK_INFO_DATA`, and `...REMOTE_KEEPALIVE`.
- Diagnostics/verification hooks are present via `AZALIA_INPUT_CRC*`, `AZALIA_CRC*`, `...LPIB`, and `...LPIB_TIMER_SNAPSHOT`.
- VGA compatibility fields include reset/clocking/map/font control in `SEQ00`-`SEQ04`, then horizontal/vertical timing and cursor/display state in `CRT00` onward.

Dependencies and integration role:
- This header has no executable logic in the visible chunk; it is consumed by low-level DRM/AMD display code that reads/writes MMIO or indirect codec registers.
- The `addressBlock` comments imply pairing with separately defined register addresses/indices in sibling ASIC headers; this file supplies the field encodings needed once a register value is accessed.
- Repetition across endpoints indicates code elsewhere can use common programming patterns while swapping endpoint-specific register names.

Risks:
- No type safety: any wrong `MASK`/`SHIFT` pairing will silently corrupt register programming.
- Heavy repetition across endpoint blocks makes copy/paste drift a real risk; review endpoint-local names carefully.
- The chunk is partial at both ends: it starts mid-definition and ends mid-`CRT16`, so some surrounding context is unavailable.
- Literal style uses `L`-suffixed constants and many `0xFFFFFFFFL` masks; callers must avoid signedness/width mistakes when combining these in C.

Study notes:
- Read by block, not linearly. The `addressBlock` comments are the real map of the hardware surface.
- For each register family, first identify capability/parameter registers, then control registers, then status/diagnostic registers.
- Because endpoint blocks are nearly identical, one good way to study is to learn one `AZF0INPUTENDPOINTx` family, then diff only the prefix changes.
- The visible `AZALIA_F2` area looks like the richer reference block: it exposes root/function metadata, sink descriptors, CS override fields, and both output/input pin variants.

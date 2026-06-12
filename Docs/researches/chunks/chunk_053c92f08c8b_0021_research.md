# Chunk Research: chunk_053c92f08c8b_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 49671-52120

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask header. It contains data-only C preprocessor definitions for Azalia/HDA audio codec bitfields: each register block comment is followed by `__SHIFT` and `MASK` macros that describe field positions and bit masks inside the corresponding hardware register.

The range has no functions, structs, enums, inline helpers, or executable statements. It starts at the `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL4_ENABLE` field group after earlier input-pin multichannel groups, then covers root/function codec parameters, sixteen `AZF0STREAM*` latency/FIFO blocks, complete `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and `AZF0ENDPOINT2` endpoint field groups, and the beginning of `AZF0ENDPOINT3`. It ends on the last visible macro for `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR11`; endpoint 3 descriptor 12 and later endpoint 3 controls continue outside this chunk.

## APIs And Data Defined

- The public API surface is 2,033 visible `#define` directives named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the least-significant bit position for fields, typically as hex constants such as `0x0`, `0x4`, `0x8`, `0x10`, or `0x1f`.
- `MASK` macros define the field bitmask, commonly single-bit masks like `0x00000001L`, byte masks like `0x000000FFL`, nibble/channel masks like `0x000000F0L`, and full-register masks like `0xFFFFFFFFL`.
- The prefix families are hardware register identifiers, not C namespaces. Consumers rely on exact token-pasted names matching the companion DCN 3.2.0 offset register names.

Major field families visible in this chunk include:

- `AZALIA_F2_CODEC_INPUT_PIN_*`: input pin multichannel enables/mutes/channel IDs, HBR capability/enable, LPIB snapshot and timer state, input activity/channel layout/status change controls, audio infoframe fields, channel status words, and input-pin widget/capability parameters.
- `AZALIA_F2_CODEC_ROOT_*` and `AZALIA_F2_CODEC_FUNCTION_*`: root vendor/device/revision/subordinate-node parameters, function power-state control, subsystem ID bytes, converter synchronization, codec reset, supported size/rate fields, stream formats, group type, and power-state capability bits.
- `AZF0STREAM0` through `AZF0STREAM15`: repeated stream FIFO and latency counter fields. Each stream exposes minimum/maximum FIFO size, maximum latency support, latency-counter reset, worst-case latency, cumulative latency, and cumulative request count.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT2`: complete endpoint converter and pin field sets for F0 audio endpoints. These include converter widget capabilities, stream format/rate controls, stream/channel IDs, digital converter status bits, stripe/ramp/GTC embedding controls, pin capabilities, unsolicited response controls, speaker/channel allocation, audio descriptors 0-13, multichannel maps, lipsync/HBR response, sink identification, hot-plug/audio enable status, default configuration, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change state, wireless display identification, remote keepalive, and endpoint audio interrupt status fields.
- `AZF0ENDPOINT3`: begins the same endpoint schema as endpoints 0-2 and reaches through audio descriptor 11 by line 52120.

## Control Flow

There is no runtime control flow in this chunk. The macros affect compiled code through register-field helper expansion.

The typical consuming flow is:

1. DCN 3.2 code includes `dcn_3_2_0_offset.h` for register addresses and this `dcn_3_2_0_sh_mask.h` for fields.
2. Register helper macros paste a symbolic register and field name into matching `__SHIFT` and `MASK` macro identifiers.
3. Read/modify/write helpers use the mask and shift to isolate or place a field value inside a 32-bit MMIO register value.
4. Higher-level display, audio, IRQ, DMUB, clock, GPIO, or GMC code observes the resulting hardware state change.

Because the file is generated data, field ordering in this chunk is not executable flow. However, repeated endpoint and stream block ordering is part of the generated register-map contract that makes instance tables predictable.

## State And Data Effects

- The chunk itself has no mutable software state and performs no hardware reads or writes.
- Its constants define how consumers interpret and update 32-bit Azalia/HDA register values.
- Hardware state reached through these fields includes audio stream FIFO sizing, latency accounting, codec reset and power-state state, digital converter enable/status bits, audio format and stream/channel selection, HDMI/DP speaker and channel allocation, HBR and lipsync capability reporting, sink information, hot-plug and audio-enable state, LPIB snapshot counters, format-change notifications, remote keepalive, and endpoint interrupt status/mask/type bits.
- Several fields are full-register views, for example `LPIB`, `LPIB_TIMER_SNAPSHOT`, channel status low/high words, GTC counter deltas, sink port IDs, and association info.
- Some masks carry write/ack/control semantics implied by their field names, such as `*_RESET`, `*_FORMAT_CHANGED_ACK_UR_ENABLE`, `*_UNSOLICITED_RESPONSE_FORCE`, and interrupt `*_FLAG`/`*_MASK`/`*_TYPE` triples. The exact runtime semantics live in the hardware spec and consuming driver code, not in this header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c` includes this header for DCN 3.2 register-resource setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c` includes it for interrupt-source field masks and shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c` includes it for DMUB/DCN 3.2 register access helpers.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c` also include this header in DCN 3.2 hardware support code.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c` includes this mask header from the broader AMDGPU side.
- The companion address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk provides field positions only, not MMIO offsets.
- Enum/value-name dependencies for many visible Azalia fields are represented in generated SoC enum headers such as `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`; this chunk contains only numeric masks/shifts.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can make otherwise-correct register writes target the wrong bitfield while still compiling cleanly.
- Mask/shift pairs must stay synchronized. Validators should expect most fields to have both a `__SHIFT` and `MASK` macro, but chunk boundaries can split groups.
- Token-pasting consumers depend on exact spelling, including endpoint instance prefixes (`AZF0ENDPOINT0` through `AZF0ENDPOINT3`), stream instance prefixes (`AZF0STREAM0` through `AZF0STREAM15`), and field suffix conventions.
- Repeated endpoint blocks are intentionally near-identical. Copy/paste or regeneration drift between endpoint instances would be hard to spot by inspection but could misprogram one audio endpoint while others work.
- Full-register masks such as `0xFFFFFFFFL` are intentional for whole-register fields. They should not be normalized away or treated as suspicious just because they bypass subfield extraction.
- Some fields use high-bit masks, for example `DOWN_MIX_INHIBIT_MASK 0x80000000L`, `INFOFRAME_VALID_MASK 0x80000000L`, and `AUDIO_ENABLED_MASK 0x80000000L`. Signedness-sensitive consumers must keep these constants in unsigned/bitwise contexts.
- Interrupt/status-looking fields distinguish flag, mask, and type bits. Incorrectly swapping `*_FLAG`, `*_MASK`, or `*_TYPE` definitions would preserve names and widths but change interrupt behavior.
- The file is generated and not a standalone semantic source of truth. Manual edits are high risk unless backed by the ASIC register database or a documented hardware erratum.

## Unresolved Cross-Chunk References

- Lines before 49671 contain earlier `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL0_ENABLE` and `MULTICHANNEL2_ENABLE` definitions, plus the header prologue and many earlier DCN 3.2 masks.
- Lines after 52120 contain the rest of `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR11`, descriptor 12/13, endpoint 3 multichannel, sink, channel-status override, LPIB, format-change, audio-status, and later generated field groups.
- Runtime users that actually program Azalia/HDA audio are outside this chunk; this report can identify field names and bit layouts but not every call path that writes them.
- Absolute register addresses require the companion offset header and base-address machinery used by DCN 3.2 register helpers.
- Hardware reset values, read/write permissions, sticky status behavior, and write-one-to-clear behavior are not expressed in this shift/mask header.

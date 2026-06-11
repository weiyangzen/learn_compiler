## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is the tail of a generated register-offset header for DCN 1.0 display/audio hardware. It does not implement logic; it defines `#define` constants mapping symbolic register names to numeric indexed offsets, mainly for the Azalia/HDA audio codec path attached to the display engine.

Important visible symbol groups:
- `ixAZALIA_F2_CODEC_*`: codec root/function/input-pin registers such as vendor/device ID, power state, stream formats, channel allocation, HBR, LPIB, and configuration defaults.
- `ixAZF0STREAM{0..15}_*`: 16 stream blocks, each exposing the same five counters/controls for FIFO sizing and latency/request accounting.
- `ixAZF0ENDPOINT{0..7}_*`: 8 output endpoint blocks with repeated converter and pin-control registers, including format, stream ID, digital converter control, audio descriptors `0..13`, sink info, hot-plug, channel status overrides, LPIB, coding type, and audio interrupt status.
- `ixAZF0INPUTENDPOINT{0..7}_*`: 8 input endpoint blocks with analogous input-converter/input-pin controls, channel allocation, hot-plug, HBR, LPIB, input-status, and infoframe registers.

Dependencies and integration role:
- The header depends on callers using these constants with indexed MMIO/register-access helpers; the `addressBlock` comments and `base address: 0x0` markers imply these are per-block local indices, not standalone absolute addresses.
- It is ABI/hardware-contract relevant: correctness of these numeric values is critical because driver code will program hardware by symbolic name through these offsets.
- The repetition across stream/endpoint instances suggests downstream code can treat each block uniformly while selecting the correct instance-specific prefix.

Risks:
- This chunk begins mid-macro (`NFIGURATION_DEFAULT_3`), so it is a partial view; nearby context may define related constants or naming patterns.
- Heavy copy/repetition means a single bad constant or wrong endpoint prefix would silently target the wrong hardware register.
- There is no type safety or structure enforcement; all protection comes from naming discipline.
- Because block bases are shown as `0x0`, misuse is easy if caller code forgets the enclosing block/address-space selection.

Study notes:
- Read the file as a hardware register catalog, not algorithmic code.
- The repeated endpoint layouts are the main pattern: converter controls at low offsets, pin/audio capability blocks next, then sink/config/hotplug/LPIB/status controls.
- `LPIB`, `HBR`, `INFOFRAME`, `CHANNEL_ALLOCATION`, and `AUDIO_DESCRIPTOR*` are the most semantically important names in this chunk for tracing HDMI/DP audio behavior.

# Chunk Research: chunk_dbb82cdc53d4_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`, lines 44881-47321.

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header fragment. It contains preprocessor constants only: every visible API is a `#define` naming either a bit-field shift (`...__SHIFT`) or bit mask (`..._MASK`) for a memory-mapped display register. There are no C functions, types, executable statements, or local algorithms in this line range.

The chunk starts inside the `HPD1_DC_HPD_INT_CONTROL` macro family and ends inside the `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` macro family, so both ends depend on adjacent chunks for complete register coverage.

## APIs And Register Surfaces

The exported API surface is the macro namespace consumed by AMD display code through register helper macros such as field extraction, field update, and register programming tables elsewhere in the driver. The key groups visible here are:

- HPD hot-plug-detect registers for HPD1 tail fields plus complete HPD2 and HPD3 blocks. These define interrupt status/control, sense bits, delayed sense, RX interrupt flags, connection and RX timers, enable bits, fast-train delays/enables, and connect/disconnect toggle-filter delays.
- HPO top-level control registers. `HPO_TOP_CLOCK_CONTROL` exposes clock-gating disable fields for display, SOC, HDMI stream/character, DP stream, and 32-symbol clocks plus a test clock select field; `HPO_TOP_HW_CONTROL` exposes `HPO_IO_EN`.
- DP stream mapper controls `DP_STREAM_MAPPER_CONTROL0` through `CONTROL5`, each mapping a stream to a link target through a 3-bit `DP_STREAM_LINK_TARGET` field.
- HDMI link, FRL, stream, audio-format, transport block, and metadata packet registers for encoder instance 0. These include enable/reset/clock controls, FRL lane/training/scrambler/meter/memory fields, stream clock/input mux/FIFO status fields, AFMT audio info/ACP/60958/CRC/status/memory controls, VPG4 generic packet registers, DME4 metadata engine controls, and HDMI TB generic packet, ACR, CRC, mode, timing, metadata, FIFO, and memory controls.
- DP stream encoder instance 0 registers. These include stream clock gating, input mux, audio enable, ramp-adjuster FIFO status, APG0 audio packet generator controls, DME5 metadata controls, VPG5 generic packet controls, and DP SYM32 encoder 0 controls.
- DP SYM32 encoder 0 registers. These cover enable/dual-pixel control, video FIFO and double-buffering, pixel format, MSA fields, hblank, generic secondary-data packet controls 0-14, SDP audio/metadata/framing/ATP controls, idle pattern, VBID and stream controls, panel replay, CRC, symbol count, ALPM sleep/wake/request/ready/hardware/status/start/interrupt controls, memory power, and spare fields.
- DP stream encoder instance 1 begins here with the same stream encoder, APG1, DME6, and VPG6 pattern as instance 0. The VPG6 block is incomplete at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in downstream register programming sequences:

- Drivers configure link/stream blocks by combining a field value shifted by `...__SHIFT` with its corresponding `..._MASK`.
- Status paths read registers and isolate fields with the masks, especially HPD status, FIFO status, CRC result/status, APG/VPG/DME status, symbol counts, and ALPM wake/status fields.
- Interrupt/status clear paths likely write clear or ack fields such as HPD interrupt ack bits, DME metadata taken/missed clear bits, APG audio CRC done clear, FIFO overflow clear, HDMI/DP CRC controls, and ALPM wake interrupt ack fields.
- Double-buffer and frame-update controls indicate synchronization points where users of these macros must coordinate packet/video updates with hardware frame timing.

## State Modeled

The macros describe hardware state rather than software-owned state:

- Hot-plug state: connection sense, delayed sense, interrupt status, RX interrupt status, polarity, enable, ack, and debounce/filter timers.
- Clock and power state: HPO clock gates, HDMI/FRL/link clocks, per-block memory power force/disable/state/default-low-power fields for FRL, AFMT, VPG, DME, APG, HDMI TB, and DP SYM32.
- Link and stream routing state: DP stream-to-link mapper target fields, HDMI stream input mux, DP stream encoder input mux, and stream/audio enables.
- Packet/audio metadata state: generic packet access/data, frame and immediate update bits, ACP/audio info/60958 channel status fields, ACR fields, VBI/GC/MPEG/ISRC metadata, APG debug packet/audio controls, and DME metadata double-buffer status/disable fields.
- Video transport state: DP SYM32 video format/MSA/VBID/stream/panel replay/CRC/idle pattern/SDP controls and HDMI TB pixel format, packet, active/blank timing, and CRC fields.
- Low-power state: DP SYM32 ALPM sleep/wake/request/ready/hardware-mode/status/start/wake-interrupt fields.

## Dependencies

This header fragment depends on the matching address header for register offsets; this file provides only field layout. Correct use requires the corresponding `dcn_4_1_0_offset.h` definitions and the AMD display register access helpers that bind register names, masks, and shifts into read/write operations.

The macro names encode hardware instance numbers and must line up with other generated tables. For example, APG0/DME5/VPG5 pair with DP stream encoder 0, APG1/DME6/VPG6 pair with DP stream encoder 1, and AFMT4/DME4/VPG4 pair with HDMI stream encoder 0 in this generated namespace. Any consumer using instance-indexed tables must preserve those relationships.

## Risks

- Because this is generated register metadata, manual edits are high risk. A wrong shift or mask silently corrupts hardware programming and can affect display link bring-up, audio packets, metadata delivery, interrupts, CRC diagnostics, or low-power behavior.
- The chunk contains many repeated register families with near-identical fields across instances. Copy/paste or generation drift is hard to notice without comparing against the hardware source of truth and adjacent instance blocks.
- Several fields are status-clear or ack style bits. Downstream code must know whether a bit is write-one-to-clear, read-only, or latch/enable; the names imply behavior but this header does not encode access semantics.
- The line range starts and ends mid-family, so a merged report must avoid treating the HPD1 and VPG6 coverage here as complete.
- Numeric masks are 32-bit constants with `L` suffixes. Consumers must avoid signed-width assumptions when composing values, especially for high-bit masks such as `0x80000000L` and `0xFF000000L`.

## Unresolved Cross-Chunk References

- The beginning of `HPD1_DC_HPD_INT_CONTROL` is outside this chunk. Its earlier shift fields and the enclosing address-block comment should be resolved from the previous chunk.
- `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` continues after line 47321. The masks for visible frame-update fields and later VPG6 registers are unresolved here.
- Address definitions, register offsets, enum-like field meanings, reset defaults, access permissions, and programming order are not present in this mask header fragment and must be researched in neighboring generated headers, AMD display code, or hardware documentation.
- Consumers of these macros are not visible in this chunk. Cross-file research is needed to identify which display paths program HPD, HDMI FRL/TB, DP stream encoder, DP SYM32, APG, DME, and VPG registers for DCN 4.1.0.

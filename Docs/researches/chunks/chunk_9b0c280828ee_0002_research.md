# Chunk Research: chunk_9b0c280828ee_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 7652-15210

## Scope

This chunk is a declaration-only segment of the Vega10 generated enum header. It contains `typedef enum` definitions and a small tail of `#define` constants for AMD display, audio, memory, color-buffer, texture-cache, shader-processor-input, and shader-queue hardware register fields. There are no functions, structs, global variables, or executable statements in this range.

The chunk begins in the middle of the Azalia F0 input-pin capability area with `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI` and related one-bit capability enums. It then moves through complete section banners for `UNP`, `DP`, `COL_MAN`, empty `MCIF_WB`, `DP_AUX`, `DSI`, `DCIO_CHIP`, `AZCONTROLLER`, `AZENDPOINT`, `AZF0CONTROLLER`, `AZF0ROOT`, `AZINPUTENDPOINT`, `AZROOT`, `DCCG`, `DCI`, `DCIO`, `AOUT`, `DCO`, `DOUT_I2C`, `FBC`, `DPCSRX`, `DPCSTX`, `CB`, `TC`, `SPI`, and `SQ`. It ends at the `SQDEC_END` macro.

## APIs And Constants

The public surface is the set of enum type names, enum constants, and final macros exposed by including `vega10_enum.h`. These names are hardware ABI values rather than type-safe software abstractions; users are expected to write them into register fields defined elsewhere.

Section counts visible in this chunk:

- `UNP`: 28 enums for underlay graphics format, tiling, crossbar, update locks, stereo flips, CRC source/line selection, rotation, pixel drop, and buffer mode.
- `DP`: 66 enums for DisplayPort stream/link training, MSA color metadata, lane counts, overflow/status ack and mask bits, DPHY training/scrambler/CRC/test controls, secondary data packet controls, MST/MSE fields, and fast-training status.
- `COL_MAN`: 13 enums for color-management update locking, input/output CSC modes, prescale, gamma, denorm clamp, regamma, global passthrough, degamma, and gamut remap modes.
- `MCIF_WB`: section banner only; no enums in this line range.
- `DP_AUX`: 31 enums for AUX HPD selection, software transaction triggers, arbitration, interrupt/status ack, DPHY TX/RX timing windows, GTC sync controls, error acknowledgements, and reset/done state.
- `DSI`: 70 enums for command/video source and destination formats, flag clearing, bit swapping, clock gating, ULPS, lane enablement, controller/video/command modes, packet/header behavior, interrupt masks/status acks, and debug/CRC controls.
- `DCIO_CHIP`: 26 enums for HPD selection, sync selection, GPIO/double-buffer behavior, muxing, polarity, and DCIO chip-level control fields.
- `AZCONTROLLER`: 35 enums for generic Azalia controller register enable/status, stream descriptor status, FIFO and interrupt controls, traffic priority, stream reset/run, format sample-rate/channel fields, controller wake/status, and debug/status values.
- `AZENDPOINT`: 27 enums for Azalia converter and pin-widget stream type, channel count, sample base, bits per sample, converter/channel selection, digital converter controls, presence detect, and pin-capability bits.
- `AZF0CONTROLLER`: one soft-reset enum.
- `AZF0ROOT`: two codec/root connectivity and length enums.
- `AZINPUTENDPOINT`: 17 input converter, channel, digital control, pin widget, unsolicited-response, connection-select, and capability enums.
- `AZROOT`: one codec function reset enum.
- `DCCG`: 54 enums for display clock gating, DFS bypass/enable controls, DTO sources, DPREFCLK programming, clock/reset selectors, pipe/DPP/performance counter muxing, GPU timer, and link/ramp controls.
- `DCI`: three enums for pipe count and pipe/surface status.
- `DCIO`: 68 enums for generic source selection, stereo sync selection, generic control/status, GSL timing/unlock, GPU timer reads, clock gating, external vsync mux/masks, soft resets, lane/interrupt selections, impedance calibration, and async debug selections.
- `AOUT`: 11 enums for audio output enable, FIFO, CRC, I2S format/alignment/order/polarity, and SPDIF inversion.
- `DCO`: 47 enums for DP debug path enable/input/error/overflow controls, power/reset controls, mux selection, many display/audio block soft resets, stereo sync source selection, DCO debug block selection, HDMI RX status timer type, and FMT420 memory source.
- `DOUT_I2C`: 22 enums for I2C go/reset/send-reset/status-reset, DDC selection, transaction count, arbitration, ack, speed threshold, DDC drive mode, stop-on-NACK, data-index writes, EDID reset, and interrupt type.
- `FBC`: one `FBC_IDLE_MASK_MASK_BITS` enum defining mask bits for pipe, display clock, DCCG, and other framebuffer-compression idle sources.
- `DPCSRX` and `DPCSTX`: three enums each for DPCS RX/TX clock and symbol-clock/debug-clock selection.
- `CB`: 14 enums for color-buffer number format, component swap, mode, rounding, source/export format, blend operations and combiner functions, blend optimization, CMASK code/addressing, memory arbitration, and performance selectors. `CBPerfSel` is a large selector table ending at `CB_PERF_SEL_RBP_INSERT_MISSING_LAST_QUAD = 0x194`.
- `TC`: six enums for texture-cache operation masks, operation codes, CHUB credit values, nack causes, and EA client IDs.
- `SPI`: eight enums for sample control, fog mode, point-sprite override, SPI performance counter selection, shader export formats, and clock-gate modes. `SPI_PERFCNT_SEL` spans shader-stage window/busy/wave/resource counters through allocation, export, and clock-gate counters ending at `SPI_PERF_PC_ALLOC_ACCUM = 0xc4`.
- `SQ`: 39 enums plus 16 macros covering texture sampling fields, resource descriptor types, selector swizzles, wave/thread-trace token types, perf selectors, indirect command controls, EDC source, rounding, interrupt word encoding, export/RAT instructions, instruction-buffer states, shader memory modes, live-buffer counter selections, and SQ register partitions/debug ranges.

The final macros define:

- `SQ_WAVE_TYPE_PS0 = 0x0`.
- SQ indirect-register partition offsets and sizes for global regs, local regs, wave hardware regs, wave SGPRs, and wave VGPRs.
- SQ graphics decode range `SQ_GFXDEC_BEGIN = 0xa000`, `SQ_GFXDEC_END = 0xc000`, and `SQ_GFXDEC_STATE_ID_SHIFT = 0xa`.
- SQ decode range `SQDEC_BEGIN = 0x2300`, `SQDEC_END = 0x23ff`.

## Control Flow

There is no runtime control flow. The only ordering is textual: enum constants are assigned fixed integer values, usually matching register-field encodings. Control behavior is implied by consumers that write these constants to memory-mapped GPU registers or use them to decode register snapshots.

Several enum groups encode hardware state-machine or command behavior despite not executing anything here. Examples include DP link training completion and video stream disable ack/mask fields, DPHY fast-training controls, DP AUX transaction triggers and arbitration ownership, DSI lane/controller enablement and interrupt acks, Azalia stream run/reset and FIFO/descriptor error fields, DCCG/DCIO reset and clock-gate controls, SPI/SQ performance selectors, and `SQ_IND_CMD_CMD`/`SQ_IND_CMD_MODE` for shader queue indirect commands.

## State Model

This header does not own mutable state. It names literal states and bitfield encodings for external hardware state:

- Boolean enable/disable, ack/mask, reset/done, and present/not-present fields are generally encoded as `0x0` and `0x1`.
- Multiplexers and selectors encode lane, pipe, clock, stream, source, channel, debug, and perf-counter choices.
- Pixel/display formats encode component depth, YCbCr/RGB metadata, DSI source/destination formats, CB number format, blend/source formats, SPI shader export formats, and SQ resource/texture fields.
- Performance-counter enums encode selector indexes. Large tables such as `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL` are effectively register-programming ABI tables.
- SQ partition macros model fixed address windows in the shader queue indirect register space.

## Dependencies

The direct dependency is normal C enum/macro syntax; no local includes or type references are introduced in this chunk. Practical dependencies are cross-file and hardware-register based:

- Register address and bitfield macros in adjacent AMD GPU headers must pair with these enum constants for writes to be meaningful.
- Driver code in the AMD DRM display, audio, and GPU paths can use these symbols when programming Vega10 registers.
- Numeric encodings depend on Vega10 hardware specifications. They must not be renumbered, auto-generated differently, or collapsed as ordinary C enum implementation details.
- The top-level include guard and GL blend aliases are outside this chunk but affect how symbols such as `BLEND_ZERO` relate to earlier `GL__*` aliases.

## Risks

- Boundary truncation: the chunk starts after the beginning of the Azalia F0 input-pin capability family. Earlier sibling enums such as DP and EAPD capability are outside this range, so any per-file summary must merge this chunk with the previous one to avoid treating the Azalia capability family as starting at HDMI.
- Boundary continuation: the chunk ends immediately after `SQDEC_END`. Later SQ instruction/opcode macro tables and later hardware blocks continue after this line, so the SQ section is not complete at this chunk boundary.
- Generated-header fragility: many names are long, mechanically generated register-field identifiers. Manual edits risk spelling drift that would break consumers using exact symbol names.
- ABI value risk: enum values are hardware encodings. Reordering, deduplicating, or converting to implicit enum values would change register programming semantics.
- Dense selector-table risk: `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL` contain hundreds of adjacent numeric selectors. Off-by-one errors, omitted reserved values, or mistaken hex constants would be difficult to detect by compilation alone.
- Duplicate semantic labels: many blocks reuse generic states such as enable/disable, true/false, ack/mask, reset/done, or source select with block-specific prefixes. Consumers must use the block-specific enum constants for the intended register field rather than assuming semantically similar constants are interchangeable.
- Reserved/undefined values: entries such as `UNDEF`, reserved SQ live-buffer selections, dummy SQ perf selectors, and named reserved modes document hardware-reserved encodings. Treating these as valid operating modes may produce undefined hardware behavior.

## Unresolved Cross-Chunk References

- The preceding chunk defines the opening of the Azalia F0 input-pin capability family and likely more Azalia endpoint fields that should be summarized together with lines 7652-7729.
- The following chunk continues SQ value definitions beyond `SQDEC_END`, likely including opcode/register/source constants that relate to `SQ_WAVE_TYPE`, `SQIND_PARTITIONS`, `SQ_GFXDEC`, and `SQDEC`.
- Register address/field headers are not in this chunk; mapping each enum to its exact register bitfield requires the corresponding Vega10 register definition headers.
- No local consumers are visible in this chunk. Usage paths in DRM display/audio/perf-counter programming must be researched outside this oversized header.

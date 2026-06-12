# Chunk Research: chunk_9f4b7fd6f2da_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 51889-54498

## Scope

This chunk is a generated-style hardware register field map for AMD DCN 3.1.2 display, link, legacy VGA, and Azalia/HDA audio blocks. It contains only comments and C preprocessor `#define` constants for register bit shifts and masks. There are no functions, structs, storage definitions, executable statements, or conditional compilation directives in the requested range.

The range starts inside the `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` definition group and ends inside the `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` group. Within the requested lines there are 2070 `#define` directives: 1032 `_SHIFT` constants and 1038 `_MASK` constants.

## APIs And Data Defined

The exposed API is a flat namespace of preprocessor symbols consumed by AMD display driver register helper code. Each register field is normally represented by a pair:

- `...__FIELD__SHIFT`: bit position used to right-shift or left-shift field values.
- `...__FIELD_MASK`: bit mask used to isolate or compose field values.

The visible register groups cover:

- Tail and continuation of `DP_SYM32_ENC3_*`: secondary data packet GSP controls 9-14, SDP stream/audio/metadata controls, video MSA/VBID/stream/panel replay/CRC controls, memory power control, and spare fields.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*`: HPO DP link encoder clock enable/status and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*`: HPO DP 32-symbol DPHY control/status, stream VC rate controls, SAT VC programming and status, training-pattern configuration, PRBS seeds, custom training-pattern payloads, error status, symbol override, and CRC configuration/status/count fields.
- `DCHVM_*`: host VM/display virtualization controls, clock gating controls, memory retention controls, RIOMMU prefetch controls, and RIOMMU status fields.
- Legacy VGA indexed blocks: sequencer registers `SEQ00`-`SEQ04`, CRT controller registers including `CRT00`-`CRT18`, `CRT1E`, `CRT1F`, and `CRT22`, graphics controller registers `GRA00`-`GRA08`, and attribute controller registers `ATTR00`-`ATTR14`.
- `AZALIA_F2_*`: function-2 output converter, pin control, pin parameter, sink descriptor, sink info, input/output CRC result, input converter/pin, and root/function codec register fields.
- `AZF0STREAM0_*` through `AZF0STREAM15_*`: repeated stream-indirect FIFO sizing, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count fields.
- Beginning of `AZF0ENDPOINT0_*`: function-0 endpoint 0 converter capabilities/control, stream format/rate support, GTC embedding and delta counters, and pin audio widget capabilities.

Most masks are 32-bit register masks with an `L` suffix. The VGA legacy blocks use narrower-looking byte masks such as `0xFFL`, while full-register fields use `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The comments partition the generated symbol stream into address blocks and register names; the preprocessor substitutes constants at compile time.

The implied external flow is:

1. Driver code includes this `_sh_mask` header with a companion register-address header.
2. Register accessor macros select a hardware register by address/index.
3. Callers use the visible `_SHIFT` and `_MASK` symbols to encode writes, decode reads, poll status bits, or update only selected fields.

The chunk itself does not enforce sequencing. Sequencing requirements for actions such as enabling DP DPHY blocks, updating SAT VC rates, resetting CRC counters, programming Azalia stream IDs, or touching VGA indexed registers must come from the consuming driver code and hardware documentation.

## State And Data Effects

No C state is allocated or mutated by this header slice. The constants describe hardware state in several register domains:

- DP symbol encoder state: SDP/GSP packet transmission enablement, one-shot triggers, double buffering, payload sizing, metadata packet timing, audio SDP fields, video stream timing/control, CRC controls/results/status, and encoder memory power/spare fields.
- HPO DP link and DPHY state: link encoder clocks, DPHY enable/reset/mode/lane count, current mode/status, VC rate numerators/denominators, SAT slot routing, training pattern selection, PRBS seeds, custom training symbols, error latches, symbol overrides, and CRC capture controls.
- DCHVM state: initialization request, display/DCF clock gating, request/response clock-request modes, GPU VM retention power request/status, RIOMMU activity, and host VM prefetch status.
- VGA state: legacy sequencer, CRT timing/cursor/display-start, graphics controller, and attribute palette/mode fields. These fields are byte-oriented and indexed rather than normal 32-bit MMIO-looking register groups.
- Azalia/HDA state: converter sample format, channel and stream ID, digital converter status bits, audio widget capabilities, pin capabilities and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel maps, IEC 60958 channel-status overrides, LPIB snapshots, format-change status, sink info, CRC results, root codec parameters, function power/reset/subsystem ID, and per-stream latency counters.

Correctness of these constants directly affects external register programming. A wrong mask or shift can silently program the wrong hardware bit even though this file has no executable behavior.

## Dependencies

This chunk depends on external files and conventions for meaning:

- Companion DCN 3.1.2 register offset/address headers provide the addresses or indirect indices for the register names represented here. This file only defines field positions and masks.
- AMD display register helper macros use the naming convention that pairs an address macro with `__FIELD__SHIFT` and `__FIELD_MASK` symbols.
- Address-block comments such as `dce_dc_hpo_dp_dphy_sym320_dispdec`, `vga_vgacrtind`, `azendpoint_f2codecind`, and `azf0stream*_streamind` indicate register-access domains, but the accessor mechanics are outside this chunk.
- The repeated `DP_DPHY_SYM320` and `DP_DPHY_SYM321` layouts depend on hardware symmetry across HPO DP DPHY instances.
- The repeated `AZF0STREAM0` through `AZF0STREAM15` layouts depend on hardware symmetry across Azalia stream-indirect instances.
- The Azalia/HDA fields depend on codec, pin widget, converter, IEC 60958, HDMI/DP audio, LPIB, and unsolicited-response semantics not defined in this header.

No local includes or macro generators are visible in the requested range.

## Risks And Invariants

- Chunk boundaries split register groups. Line 51889 starts after the first several `GSP_CONTROL9` shift definitions, and line 54498 stops after only two shift definitions for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`.
- Shift/mask pairs must remain aligned. For example, high-bit fields use masks such as `0x80000000L`, full-register counters use `0xFFFFFFFFL`, and narrow VGA fields use byte-sized masks even though they are still expressed as long literals.
- The generated names are highly repetitive. Mistyping an instance number such as `SYM320` versus `SYM321`, `STREAM10` versus `STREAM1`, or `AZALIA_F2` versus `AZF0ENDPOINT0` would still compile if a different macro exists, but would target a different hardware field.
- Repeated schemas are an important invariant: the two DP DPHY instances mirror each other, the 16 Azalia stream blocks mirror each other, and many audio converter/pin fields repeat between function-2 and function-0 endpoint definitions. Divergence should be treated as hardware-specific unless verified.
- Some aliases intentionally share the same bit position and mask, such as `STREAM_TYPE` and `STREAM_TYPE_R` in `AZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.
- Manual edits are risky because this is register ABI data. Reordering lines is usually harmless to the preprocessor, but changing literal values, suffixes, or macro names can break driver field updates across the codebase.
- `0xFFFFFFFFL` and top-bit masks rely on consumers treating values as register bit patterns. Signed arithmetic on `long` masks would be a portability hazard.

## Unresolved Cross-Chunk References

- The beginning of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` is before this chunk, including the comment header and earlier shift definitions for video/idle continuous transmission, one-shot trigger, double buffering, payload size, SOF reference, and deadline-missed fields.
- The rest of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` continues after this chunk, including remaining capability shifts and all masks.
- Earlier chunks are needed to confirm the complete `DP_SYM32_ENC3` packet/control layout before `GSP_CONTROL9`.
- Later chunks are needed for the remainder of `AZF0ENDPOINT0` and any additional endpoint/input endpoint repetitions.
- Companion address headers and runtime accessor code are outside this chunk, so actual MMIO addresses, indirect index selection, locking, polling loops, and side effects are unresolved here.

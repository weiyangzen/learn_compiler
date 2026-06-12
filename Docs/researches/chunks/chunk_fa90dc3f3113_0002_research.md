# Chunk Research: chunk_fa90dc3f3113_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 8613-15195

## Scope

This chunk is a middle slice of the generated-style SOC21 enum header. It contains C `typedef enum` declarations only: no functions, structs, executable statements, register offsets, bit masks, or include-guard boundaries are visible in this range.

The range defines 483 enum typedef blocks. It starts with the final enum from the preceding `DP_STREAM_MAPPER` section, then covers complete enum sections for HDMI/DP display encoders, APG/DCIO/PWRSEQ, Azalia audio, DSC/DWB/RDPCS, GDS/CB/SC/TC/GL2/RLC, and the beginning of SPI. The range ends in the middle of `SPI_PERFCNT_SEL`, so that enum is not complete in this chunk.

## APIs And Data Defined

The exported API is a set of globally visible C enum type names and enumerator constants. These names are part of the compile-time contract used by SOC21 driver code and generated register programming code to avoid raw numeric literals when programming hardware fields.

The visible enum sections are:

- Pre-section carry-over: `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET`, mapping a DP stream to link 0, link 1, or reserved.
- `HDMI_STREAM_ENC`: 10 enums for HDMI stream encoder double-buffer disable, DSC mode, enable/reset/read-clock controls, ODM combine mode, overflow/underflow status, programmable overwrite level selection, pixel encoding, and stream-active state.
- `HDMI_TB_ENC`: 32 enums for HDMI transport block packet generation and state, including borrow-buffer memory power state, borrow mode, ACP/ACR/audio-info/general-control/generic/ISRC/metadata packet send/continuous controls, CRC tap/type, deep color depth, DSC mode, enable/reset/sync phase, pixel encoding, and input FIFO error type.
- `DP_STREAM_ENC`: 5 enums for DP stream encoder overflow/underflow, overwrite level selection, read-clock source, reset control, and stream-active status.
- `DP_SYM32_ENC`: 19 enums for HPO DP symbol encoder state, including audio mute, one-shot versus continuous mode, CRC validity, component depth, enable/reset, GSP deadline/trigger/payload settings, memory power force/default state, overflow/pending states, pixel encoding/type, SDP priority, SOF reference, and video-stream defer behavior.
- `DP_DPHY_SYM32`: 18 enums for DP physical-symbol layer CRC start/end/tap choices, CRC symbol-count selection, enable/reset/status, encryption type, mode, lane count, rate-update pending, SAT update status, stream override, and training-pattern selection.
- `APG`: 14 enums for audio packet generator CRC channel selection, continuous CRC control, ACP type, DTO base/divider/multiplier, debug muxing, DP ASP channel override, memory power state/force/disable, packet source selection, and ramp sign.
- `DCIO`: 32 enums for display I/O routing and debug controls: PWM frame-start display selection, clock test selection/gating, async debug selects, DCRXPHY/DSYNC resets, generic clock sources, GPU timer read/start controls, genlock/swaplock masks, external vsync muxing, DPCS interrupt state, HPO encoder source selection, UNIPHY channel crossbar/impedance/link controls, and HPD mask enabling.
- `DCIO_CHIP`: 21 enums for AUX/I2C/GPIO/pad-level chip controls, including AUX voltage/current/slew/hysteresis/receiver/spike/VOD settings, GPIO masks, HPD selection, I2C compensation/slew/receiver/VPH, inversion/mask/pad mode/power-down, and 27 MHz reference source selection.
- `PWRSEQ`: 17 enums for panel power sequencing and backlight PWM controls, including PWM override enables, debug input clock selection, PWM enable/fractional enable, group lock/readback/update controls, GPIO mask enabling, panel BLON/DIGON target/polarity, sync polarity, target state, and VARY_BL override.
- `AZCONTROLLER`: 35 enums for HDA/Azalia controller state, including CORB/RIRB sizes and pointer resets, global capabilities/status/control bits, immediate command status, RIRB interrupt controls, stream synchronization bits for streams 0 through 15, DMA position buffer enable, and generic enable/status reserved states.
- `AZENDPOINT`: 28 enums for F2 codec output converter/pin controls, including converter format bits per sample, channel count, sample divisor/multiple/base rate, stream type, digital converter keepalive/digital enable/V bit, DP/HBR/HDMI capabilities, multichannel mute and mode fields, unsolicited response enabling, and output widget enable.
- `AZF0CONTROLLER`: 6 enums for audio controller soft reset and memory power disable/force/select controls.
- `AZF0ROOT`: 2 enums for root audio input/port connectivity.
- `AZINPUTENDPOINT`: 17 enums for F2 input converter format/digital controls and input pin multichannel mute, unsolicited response, and widget input enable fields.
- `AZROOT`: 1 enum for F2 codec function reset.
- `AZF0STREAM`: 1 enum for Azalia latency counter control.
- `AZSTREAM`: 14 enums for output stream descriptor status/control fields, including completion/error/FIFO interrupt status and enables, stream reset/run, traffic priority, and stream format bits per sample, channel count, sample divisor/multiple/base rate.
- `AZF0ENDPOINT`: 34 enums for F0 converter and pin widget capability reporting, including amplifier override/presence, channel capability, connection list, digital/format override, LR swap, power control, processing widget, stripe, widget type, unsolicited response, multichannel mode, HBR capability, and pin capability flags.
- `AZF0INPUTENDPOINT`: 35 enums mirroring F0 input converter and input pin widget/pin capability reporting, including input-pin DP/HDMI flags.
- `DSCC`, `DSCCIF`, and `DSC_TOP`: 15 enums total for display stream compression component depth, DSC version, enable/reset, line-buffer depth, memory power controls/state, compressed-interface input pixel format, top-level clock gating, enable, and test clock muxing.
- `DWB_TOP` and `DWBCP`: 21 enums for display writeback CRC source/continuous mode, overflow interrupt/status, debug/test clock selection, memory power state/force, frame-capture eye/rate/stereo polarity, gamut remap coefficient/mode, OGAM LUT segmentation, host/read/debug color selection, OGAM mode, PWL disable, and OGAM source select.
- `RDPCSPIPE`: 49 enums for redriver/retimer DP/HDMI PCS pipe controls, including lane/APB/pipe/SRAM clocks, FIFO and SRAM resets/enables, debug and interrupt masks, DP-alt toggle state, encoder and pack modes, PHY CR mux/para/ref range, SRAM init/load status, MPLLB dividers, DP TX termination/detect/rate/width/pstate, PHY interface width/rate/reference alt clock, test clock selection, lane pack/order controls, and RDPCS memory power controls.
- `GDS`: 1 large `GDS_PERFCOUNT_SELECT` enum for global data share performance counter event selection.
- `CB`: 11 enums for color buffer/blend behavior: blend operations and optimization, CB mode, clear/op filter selections, a large `CBPerfSel` event selector, RAM list selection, CMASK codes, combine functions, memory arbiter mode, and source format.
- `SC`: 27 enums for scan converter/binning/raster mapping and performance state: bin events/map/size/mode, coverage-to-shader selection, packer/RB/SC/SE map and coordinate selectors, a large `SC_PERFCNT_SEL` event selector, uncertainty region mode/multiplier, VRS combiner mode, and VRS rate encoding.
- `TC`: 4 enums for texture/cache client IDs, NACK fault reasons, a large `TC_OP` memory operation selector, and masks that classify operation encodings.
- `GL2`: 4 enums for GL2 client IDs, NACK fault reasons, a large `GL2_OP` memory operation selector, and masks that classify operation encodings.
- `RLC`: 4 enums for RLC doorbell mode, perf counter select, perfmon state, and RSPM command values.
- `SPI`: 5 visible enum starts for clock-gate base/mode, fog mode, late-bin waves select, and the beginning of `SPI_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow in this chunk. Each declaration is static compile-time data describing the numeric values accepted by hardware register fields or reported from those fields.

Typical consuming control flow is external:

1. SOC21 display, graphics, audio, or KFD code includes generated offset/mask headers plus `soc21_enum.h`.
2. Driver code selects an enumerator such as a pixel format, reset state, packet send mode, memory power state, performance counter event, or hardware operation code.
3. The selected value is shifted or packed through register helper macros and written to MMIO, or a readback value is decoded against these enum constants.

The only direct include found in the limited tree search is `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, which includes `soc21_enum.h` beside `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`. Many display-side symbols in this chunk also match semantic constants used by DCN HPO encoder code and generated DCN mask headers, but those files often get equivalent definitions through their own generation path rather than directly including this SOC21 enum header.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes. The enum values describe mutable hardware state in consumers:

- Display stream state: HDMI/DP encoder enable/reset/status fields, DSC mode, ODM combine mode, pixel encoding, component depth, stream activation, FIFO errors, CRC selection/status, packet transmit controls, audio mute, and video defer behavior.
- Display I/O and panel state: DCIO clock/debug/mux controls, UNIPHY channel and HPD controls, AUX/I2C/GPIO pad configuration, panel power sequencing, and backlight PWM behavior.
- Audio state: Azalia CORB/RIRB/controller reset, stream descriptor run/reset/status fields, converter stream format, input/output pin capabilities, unsolicited response controls, HBR/HDMI/DP capability flags, and widget enable/mute states.
- Compression and writeback state: DSC enable/version/depth/line-buffer and memory power controls, DWB capture rate/eye/stereo settings, CRC sources, writeback overflow state, gamut remap, and OGAM LUT controls.
- Graphics/performance state: RDPCS PHY/pipe control values, GDS/CB/SC/SPI performance event IDs, blend and CMASK encodings, raster/binning/VRS encodings, TC/GL2 client and operation IDs, and RLC perf/RSPM/doorbell state.

Because the declarations are global C symbols, the local failure mode is usually compile-time name collision or missing-name failure. Runtime failure appears in consumers as hardware misprogramming if an enum value is changed, removed, or applied to the wrong generation/register field.

## Dependencies

- The full file include guard and license are before this chunk; this range depends on the earlier `#if !defined (_soc21_ENUM_HEADER)` / `#define _soc21_ENUM_HEADER` context and the closing `#endif` near the end of the file.
- These enum names are intended to pair with SOC21 generated register offset and mask headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`, especially DCN/display, GC, and audio register headers that define the corresponding register fields.
- Register programming depends on AMDGPU/DC register helper macros outside this chunk, such as field packing/update helpers that combine enum values with `__SHIFT` and `_MASK` definitions.
- KFD SOC21 queue-management code includes this header together with GC 11 offset/mask headers. The visible KFD use in this search is from earlier enum values outside this chunk (`SH_MEM_ALIGNMENT_MODE_UNALIGNED`), showing the header is a broad SOC21 enum namespace rather than a chunk-local dependency.
- Display HPO code references names equivalent to several `DP_SYM32_ENC_*` enumerators visible here, and DCN 3.x generated mask headers provide the field names those values are packed into. Those are semantic cross-references; direct inclusion paths may differ.
- Similar enum domains exist in other ASIC-family headers such as `navi10_enum.h`, `soc24_enum.h`, and `vega10_enum.h`. They are comparison points, not substitutes for SOC21 numeric contracts.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware ABI data; changing a literal can silently select a different hardware mode, packet behavior, perf event, cache operation, or fault code.
- Enumerator spelling is API. Code may reference the unscoped constants directly, and generated helpers may assume exact names. Renaming an enum type or enumerator can break builds even when the numeric value is unchanged.
- The header uses many generic enumerator names, especially in CB/SC sections (`BLEND_*`, `COMB_*`, `SOURCE_*`) and power/reset sections. Because C enum constants share one namespace, collisions with other generated headers or OpenGL-style aliases are a real risk; the file-level guards and include ordering matter.
- Several domains use reserved values or sparse encodings. Consumers must not treat every enum as a dense zero-based range. Examples include `HDMI_TB_ENC_ACR_N_MULTIPLE`, `GDS_PERFCOUNT_SELECT`, `CBPerfSel`, `SC_PERFCNT_SEL`, `TC_OP`, `GL2_OP`, and `SPI_PERFCNT_SEL`.
- Some names encode status readbacks rather than writable controls, such as overflow, pending, FIFO full/empty, reset done/status, CRC valid, and NACK/fault enums. Using them as writable policy values would be a consumer bug.
- Repeated families must stay aligned across instances and stages. Examples include Azalia stream synchronization 0-15, multichannel mute 0-7, pixel shader PS0-PS3 performance events, SA/SQ export counters, RDPCS lane/PHY controls, and SC/CB performance selectors.
- The chunk ends inside `SPI_PERFCNT_SEL`; any analysis or generated documentation must not report that enum as complete from this chunk alone.
- This is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from matching offset/mask headers.

## Unresolved Cross-Chunk References

- Lines 8580-8612 contain the `DP_STREAM_MAPPER Enums` section header and comment introducing `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET`; this chunk starts at the enum body line, so the section header is outside the requested range.
- Lines 1-8612 contain the include guard, GL alias macros for non-driver builds, earlier SOC21 enum sections, and the beginning of the display enum sequence. Those definitions are required to understand whole-file namespace and collision behavior.
- Lines 15196-15272 continue and close `SPI_PERFCNT_SEL`, adding accumulator/export/starvation/stall/throttle/busy events. This chunk stops at `SPI_PERF_RA_ACCUM1_SIMD_FULL_GS`, so the SPI perf event domain is incomplete here.
- Lines after 15272 continue the SPI enum section and later SOC21 enum sections through the final `#endif`; downstream chunks must cover those values before a per-file merged report can claim full coverage.
- Matching register field masks, shifts, offsets, and actual programming call sites are outside this enum header. This chunk identifies semantic value domains but cannot by itself identify every register field that accepts each value.

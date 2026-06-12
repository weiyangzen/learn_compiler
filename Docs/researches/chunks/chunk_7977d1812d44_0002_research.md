# Chunk Research: chunk_7977d1812d44_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 8447-14865

## Scope

This chunk is a generated Navi10 hardware enumeration slice. It contains symbolic numeric values for display I/O, Azalia audio, display compression/writeback/link blocks, graphics pipeline blocks, caches, shader units, and performance-counter selectors.

The range is data-only C header content. It has no functions, structs, inline helpers, or executable statements. The requested range starts inside the body of `DCIO_DIO_OTG_EXT_VSYNC_MUX` and ends inside the body of `GL1C_PERF_SEL`, so it is not a syntactically complete standalone header fragment.

Visible section headers in this chunk cover `DCIO_CHIP`, `AZCONTROLLER`, `AZENDPOINT`, `AZF0CONTROLLER`, `AZF0ROOT`, `AZINPUTENDPOINT`, `AZROOT`, `AZF0STREAM`, `AZSTREAM`, `AZF0ENDPOINT`, `AZF0INPUTENDPOINT`, `DSCC`, `DSCCIF`, `DSC_TOP`, `CNV`, `WBSCL`, `DPCSRX`, `DPCSTX`, `RDPCSTX`, `CB`, `TC`, `GL2`, `SPI`, `SQ`, `COMP`, `GE`, `GB`, and `GLX`.

## APIs And Data Defined

- The public API surface is a large set of `typedef enum` types and `#define` constants consumed by AMDGPU code as hardware register-field values.
- The visible range contains 427 `typedef enum` declarations that begin in this range, 85 `#define` constants, and one enum body that began before the range (`DCIO_DIO_OTG_EXT_VSYNC_MUX`).
- Early DCIO values cover external VSYNC muxing/masking, soft-reset fields, PHY lane selection, DPCS interrupt type/mask, GPU timer read selection, impedance-calibration delay, and UNIPHY impedance-calibration source selection.
- `DCIO_CHIP` enums describe HPD sampling, DDC/DP and I2C/AUX pad modes, polarity inversion, GPIO masks/drives/enables, multi-bit mask constants, reference-clock source selection, DVO reference options, SPDIF test/output mode, AUX/I2C slew and receiver tuning, and AUX/I2C power/comparator receiver selection.
- Azalia/HDA controller and endpoint enums define controller register enable/status bits, global capabilities/control/status, stream synchronization flags for streams 0-15, CORB/RIRB reset/size/interrupt bits, immediate-command status, DMA position buffer enable, codec converter format fields, digital converter bits, pin widget control, unsolicited response enable, multichannel mute/enable flags, descriptor format fields, codec reset, latency counter, output stream descriptor status/control fields, and codec/widget capability flags.
- `DSCC`, `DSCCIF`, and `DSC_TOP` enums describe DSC reset/version, line-buffer depth, bits per component, enable and memory-power controls, input pixel format, clock gating, and test clock muxing.
- `CNV` and `WBSCL` enums describe display writeback enable/clock/memory-power state, output bpc, frame capture rate/enable, cropping, interlacing, stereo mode/polarity/split, update lock/pending state, CSC bypass, test CRC control, scaler coefficient RAM indexing, phase/filter/tap selection, overflow/conflict interrupt types, backpressure counting, and outside-pixel handling.
- DPCS/RDPCS enums describe RX/TX clock selection, DVI link mode, resets, FIFO lane enables, clock gates, interrupt masks, memory power state, PHY reference/rate/width/termination controls, DP TX power state, detect-RX result, clock divider values, and test clock selection.
- `CB`, `TC`, `GL2`, `SPI`, `SQ`, `GE`, `GB`, and `GLX` sections define graphics pipeline and performance selector values: color-buffer modes/blends/masks/formats/perf selectors, texture/cache operation masks and opcodes, SPI shader/fog/point-sprite/perf selections, SQ texture/resource formats, SQ wave/perf/debug/thread-trace/watch/scheduler controls, shader exception and wait-count macros, GE primitive/topology/tessellation/stage/draw and perf selectors, GB EDC mode, and GLX cache/arbiter perf selectors.
- The macro constants in the SQ and COMP areas define register-index windows, wave register-bank offsets/sizes, graphics decoder ranges, dispatcher constants, maximum SGPR/VGPR program values, exception encodings, privileged instruction IDs, `s_waitcnt` immediate bit layouts, EDC FUE source identifiers, and COMP data/control field widths.

## Control Flow

There is no runtime control flow in this chunk. It defines symbolic constants that are substituted at compile time into later register programming, packet construction, debug, and performance-counter selection code.

The typical consuming flow is:

1. AMDGPU source files include `navi10_enum.h` along with matching Navi10 register offset and shift/mask headers.
2. Driver code writes a register field, builds a packet, selects a performance counter, or decodes hardware state using one of these enum constants.
3. The numeric value is passed through register-field macros or command/register programming helpers to the GPU.
4. Hardware interprets the encoded value as a mode, status, reset bit, selector, format, topology, cache operation, shader debug setting, or perf-count source.

This chunk therefore affects control flow indirectly. A wrong enum value can select a different hardware path, route interrupts differently, reset or power-gate the wrong sub-block, encode an unsupported audio/display format, or gather the wrong performance counter.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use the constants to mutate GPU hardware state through MMIO writes, command packets, stream descriptors, audio codec verbs, display writeback/scaler controls, and shader/graphics pipeline setup.
- Display-related state affected by consumers includes DCIO pad behavior, VSYNC routing, DPCS/RDPCS clock/reset/PHY state, DSC enable/memory-power state, CNV writeback capture state, and WBSCL coefficient/filter/control state.
- Audio state affected by consumers includes Azalia global controller reset/flush/unsolicited-response state, CORB/RIRB DMA ring state, stream run/reset/interrupt/status bits, converter sample format, pin widget controls, mute flags, codec reset, and endpoint capability reporting.
- Graphics state affected by consumers includes primitive type, index type, draw source, tessellation mode, shader stage enablement, color-buffer format/blend/mask behavior, texture/cache request modes, shader resource format interpretation, shader exception/debug/thread-trace state, and perf-counter mux selections.
- Several enums intentionally encode reserved values. Consumers must preserve those values when matching hardware encodings, but should not assume reserved values are valid operational choices.

## Dependencies

- `navi10_enum.h` is included by multiple AMDGPU components, including `amdgpu/gfx_v10_0.c`, `amdgpu/gfx_v11_0.c`, `amdgpu/gmc_v10_0.c`, `amdgpu/gmc_v11_0.c`, `amdgpu/mmhub_*`, `amdgpu/gfxhub_*`, `amdgpu/athub_v3_0.c`, and `amdkfd/kfd_device_queue_manager_v10.c`.
- Register access depends on matching Navi10 generated headers such as offset and shift/mask headers. This chunk supplies encoded field values, not register addresses or bit positions.
- Display and audio meanings depend on the generated DCIO/Azalia/DCN register definitions and the code paths that program those registers.
- Graphics meanings depend on GFX10/Navi10 command processor, shader, cache, texture, color-buffer, geometry, and performance-counter register definitions.
- The numeric values are an ASIC contract. The authoritative source is the generated hardware register database used to produce this header, not local naming conventions.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Changing a constant can compile cleanly while programming a different hardware mode or selecting the wrong counter.
- Names are also API. Driver code may refer to these symbols directly; renaming a constant or typedef breaks compilation even if the value is unchanged.
- The range begins and ends inside enum definitions. Chunk-local parsers must account for `DCIO_DIO_OTG_EXT_VSYNC_MUX` starting before line 8447 and `GL1C_PERF_SEL` continuing after line 14865.
- Reserved constants are deliberate hardware encodings. Cleanup that removes or renumbers `_RESERVED` values would corrupt enum-to-field mapping.
- Several domains use similar value patterns, such as enable/disable, reset assert/deassert, interrupt mask enable/disable, stream format fields, and perf selectors. Similar names across domains are not interchangeable.
- Some generated names contain apparent typos or legacy spellings, for example `STEAM` in stream synchronization names and `MASIK` in `DCIOCHIP_MASIK_5BIT_*`. These should be treated as stable generated API unless the whole tree is updated consistently.
- Large performance selector enums such as `CBPerfSel`, `SPI_PERFCNT_SEL`, `SQ_PERF_SEL`, and `GE_PERFCOUNT_SELECT` are especially sensitive to insertion/removal because consumers and hardware expect fixed selector numbers.
- The non-enum SQ macros encode bit layouts, register windows, and sentinel instruction IDs. Treating them as arbitrary constants rather than packed hardware encodings can produce bad debug, trap, or wait-count behavior.

## Unresolved Cross-Chunk References

- Lines before 8447 contain the `typedef enum DCIO_DIO_OTG_EXT_VSYNC_MUX {` declaration and earlier DCIO enum sections needed for a complete syntactic view of the first visible enum.
- Lines after 14865 contain the remaining `GL1C_PERF_SEL` values, the closing `} GL1C_PERF_SEL;`, the following `GL1CG_PERF_SEL`, later `TP` and subsequent enum sections, and the file's final include-guard close.
- The matching register offset and shift/mask headers are outside this chunk, so the exact register fields that consume each enum cannot be resolved from this slice alone.
- The generated source database for Navi10 enum values is not visible, so the reason for reserved holes, duplicated patterns, and legacy spellings cannot be verified locally.
- Actual runtime call paths that program these values are in AMDGPU display, audio, GFX, GMC/MMHUB/GFXHUB, KFD, and performance-counter code outside this chunk.

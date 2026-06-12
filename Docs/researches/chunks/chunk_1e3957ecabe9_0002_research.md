# Chunk Research: chunk_1e3957ecabe9_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`  
Line range: 8496-14962

## Scope

This chunk is a generated AMD SOC24 register enum header slice. It contains C `typedef enum` declarations and a small set of `#define` constants used as symbolic values for hardware register fields. There are no functions, structs, inline helpers, control-flow statements, memory accesses, or runtime state mutations in this range.

The chunk starts at the closing line of `DP_STREAM_ENC_READ_CLOCK_CONTROL` and then defines 445 enum typedefs plus 27 preprocessor constants. It ends in the middle of the large `PH_PERFCNT_SEL` enum, after `PH_PERF_SEL_SC3_PA4_DATA_FIFO_WE = 0x000001b1`; the remaining entries and closing typedef are outside this chunk.

## API Surface

The public API exposed here is symbolic numeric constants for driver code that programs SOC24 GPU/display/audio/graphics registers. Consumers include this header and use enum names or macro names directly as bitfield values. Major groups visible in the slice:

- DisplayPort stream and symbol encoder values: `DP_STREAM_ENC_RESET_CONTROL`, `DP_STREAM_ENC_STREAM_ACTIVE`, `ENUM_DP_SYM32_ENC_*`, and `ENUM_DP_DPHY_SYM32_*` cover reset, enable, stream activity, CRC mode, pixel encoding, component depth, GSP secondary data packet behavior, DP lane count, training/test pattern selection, output mode, scheduler state, and power states.
- Audio packet generator and display IO values: `APG_*`, `DCIO_*`, `DCIOCHIP_*`, and `PWRSEQ_*` cover APG audio CRC/debug selections, memory power control, Display Core IO clock/debug muxes, GPIO/generic sync routing, GPU timer read/start selection, DIO external vsync muxes, DPCS interrupt state, uniphy routing, AUX/I2C pad tuning, HPD selection, panel power sequencing, PWM enable/override, lock/update controls, and GPIO mask values.
- Azalia/HDA controller, root, endpoint, stream, and codec values: `AZ_*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`, `STREAM_*_SYNCHRONIZATION`, `MEM_PWR_*`, and `CC_RCU_*` cover CORB/RIRB size and reset, global control/status, unsolicited response, immediate command status, stream synchronization bits, converter sample format fields, digital converter flags, pin/channel mute controls, widget capabilities, pin capabilities, codec reset, latency counter control, stream descriptor status/interrupt/run/reset fields, and DC audio connectivity.
- Display Stream Compression and display writeback values: `DSCC_*`, `DSCCIF_*`, generic `CLOCK_GATING_DISABLE_ENUM`, `ENABLE_ENUM`, `TEST_CLOCK_MUX_SELECT_ENUM`, `DWB_*`, `FC_*`, and `DWBCP` enums cover DSC version, bits per component, line buffer depth, input format, clock gating, DWB CRC, overflow status, debug select, memory power, frame capture, gamut remap, LUT configuration, OGAM mode, and PWL controls.
- RDPCS/RDPCSTX PHY and link-control values: `RDPCSTX_*`, `RDPCS_*`, and `RPDCSTX_*` cover RDPCS clock enables/gates, soft resets, TX FIFO enable/lane masks, FIFO status, DP Alt Mode interrupt/toggle masks, PHY mux/reference/rate/width/power state/divider/termination settings, debug OCLA/test clock selection, SRAM memory power control, and bit/lane packing.
- RLC and COMP values: `RLC_DOORBELL_MODE`, `RLC_PERFCOUNTER_SEL`, `RLC_PERFMON_STATE`, `RSPM_CMD`, `CSCNTL_TYPE`, `CSDATA_TYPE`, plus `CSDATA_*` and `CSCNTL_*` width macros define queue/doorbell/perfmon/RSPM command selections and command-stream control/data widths.
- Graphics front-end, command processor, cache/request, color-buffer, and primitive-hub values: `GE*`, `VGT_*`, `WD_IA_*`, `CHA_PERF_SEL`, `CHC_PERF_SEL`, `GRBM_PERF_SEL`, `CPC_*`, `CPF_*`, `CPG_*`, `CP_*`, `GCRPerfSel`, `GC_EA_CPWD_PERFCOUNT_SEL`, `GCVML2_*`, `GCUTCL2_PERF_SEL`, `BlendOp`, `BlendOpt`, `CBMode`, `CBPerf*`, `CombFunc`, `MemArbMode`, and the visible prefix of `PH_PERFCNT_SEL`.

The numeric macros in this range are also part of the API: `GSTHREADID_SIZE`, `IQ_*` retry/interrupt constants, `VMID_SZ`, and register-space range constants such as `CONFIG_SPACE*_START/END`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, and `CONTEXT_SPACE_*`.

## Control Flow

There is no executable control flow. The only ordering dependency is C declaration order:

- Each enum is independent unless a consumer depends on declaration availability by including this header.
- The first line closes an enum opened before this chunk; line 8496 cannot stand alone outside the full header.
- `PH_PERFCNT_SEL` begins at line 14528 and is incomplete at line 14962, so parsing this chunk in isolation as C is invalid. The full header depends on later lines for the rest of that enum and its closing typedef.

## State and Data Semantics

The state represented here is hardware state, not software-owned mutable state. Each enum maps a named register-field value to an explicit integer, almost always `0x0`, `0x1`, or a dense field encoding. Important semantic patterns:

- Binary enable/reset/status fields use `*_DISABLE/ENABLE`, `*_DEASSERT/ASSERT`, `*_NOT_RESET/RESET`, `*_INACTIVE/ACTIVE`, or similar paired values.
- Power-management fields use recurring encodings for on, light sleep, deep sleep, and shutdown states or force requests.
- Audio format enums encode HDA/Azalia sample rate, divisor, multiplier, channel count, stream type, bits per sample, and digital converter status flags.
- Performance counter enums encode event selector IDs. Large groups such as `GCRPerfSel`, `CBPerfSel`, and `PH_PERFCNT_SEL` are especially sensitive to exact numeric values because driver code writes these selectors directly into performance counter configuration registers.
- Register-space macros encode address ranges; off-by-one or truncation errors in these constants could misclassify register windows.

## Dependencies

This chunk depends on the rest of `soc24_enum.h` for include guards, copyright/license text, earlier alias definitions, and complete declarations split across chunk boundaries. The enums are hardware-contract definitions generated from AMD SOC24 register metadata and depend semantically on matching register headers that define field names, masks, shifts, and register addresses.

Likely consumers are AMDGPU display, audio, graphics, and performance-monitoring code under `drivers/gpu/drm/amd/`, especially code that programs Display Core, Azalia/HDA audio, command processor, graphics front end, color buffer, and performance counter registers. There are no local includes or function calls in this slice.

## Risks

- Boundary risk: the chunk starts after the opening of `DP_STREAM_ENC_READ_CLOCK_CONTROL` and ends before the close of `PH_PERFCNT_SEL`; chunk-only parsing or automated extraction would fail unless adjacent chunks are joined.
- Numeric ABI risk: changing any enum value or macro value can silently program the wrong hardware mode, event selector, register-space range, or power state.
- Name collision risk: this header uses global typedef and enumerator names, including generic names such as `POWER_STATE_ENUM`, `ENABLE_ENUM`, `CLOCK_GATING_DISABLE_ENUM`, `BlendOp`, `CombFunc`, and `MemArbMode`; inclusion order and duplicate generated headers could create conflicts.
- Repeated pattern risk: many enums have nearly identical binary names for enable, mask, status, reset, and interrupt fields. Manual edits are easy to make in the wrong group.
- Reserved/value-gap risk: several enums intentionally include reserved values or non-contiguous encodings. Consumers should not assume all values in a numeric range are valid.
- Performance-counter completeness risk: `PH_PERFCNT_SEL` is a long dense selector table spanning beyond this chunk. Any report or tooling that only sees this chunk will have an incomplete selector domain.

## Unresolved Cross-Chunk References

- `DP_STREAM_ENC_READ_CLOCK_CONTROL` is opened before line 8496; this chunk only contains its closing typedef line.
- Earlier chunks likely define the rest of `DP_STREAM_ENC` and preceding display enum groups that contextualize `DP_STREAM_ENC_RESET_CONTROL` and `DP_STREAM_ENC_STREAM_ACTIVE`.
- `PH_PERFCNT_SEL` continues after line 14962. The closing brace, typedef alias, and later `PH_PERF_SEL_*` constants must be resolved from the next chunk.
- The header guard ending and subsequent enum groups are outside this chunk.
- Register definitions that consume these symbolic values are not in this file slice; resolving exact field-to-enum relationships requires cross-referencing SOC24 register headers and AMDGPU call sites.

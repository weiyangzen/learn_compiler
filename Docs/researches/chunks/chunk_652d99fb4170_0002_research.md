# Chunk Research: chunk_652d99fb4170_0002

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`
Line range: 6776-7252

## Scope

This chunk covers the end of `CalculateSwathAndDETConfiguration()` and complete definitions for several static Display Mode Library helpers:

- `CalculateSwathWidth()`
- `CalculateExtraLatency()`
- `CalculateExtraLatencyBytes()`
- `CalculateUrgentLatency()`
- `UseMinimumDCFCLK()`
- `CalculateUnboundedRequestAndCompressedBufferSize()`
- `UnboundedRequest()`

The requested range starts inside `CalculateSwathAndDETConfiguration()`, after earlier code has already derived maximum/minimum swath sizes and selected swath candidates for each active plane. The range ends immediately after `UnboundedRequest()`.

## APIs And Outputs

`CalculateSwathAndDETConfiguration()` tail, visible at lines 6776-6816, finalizes per-plane swath and DET allocation:

- Chooses luma/chroma swath heights from maximum or minimum values based on whether the max luma and chroma swaths fit within half of the plane DET budget.
- Splits the rounded DET buffer between luma and chroma. No chroma gives the full buffer to luma; roughly balanced swath byte demand gives a 50/50 split; luma-heavy demand gives luma two thirds rounded down to a KiB boundary.
- Sets `ViewportSizeSupportPerPlane[k]` and may clear the aggregate `*ViewportSizeSupport` if minimum swath storage does not fit or if luma/chroma swath width exceeds the maximum supported viewport width.

`CalculateSwathWidth()` computes per-plane swath widths and upper-bound request widths:

- Inputs are active plane count, source format/scan, viewport and surface dimensions, ODM combine state, DPP count, block dimensions, blend/timing links, and horizontal scaling ratio.
- Outputs include single-DPP swath widths, active swath widths, maximum swath heights, and luma/chroma upper-bound swath widths aligned to 256-byte block dimensions.
- Chroma width is halved for 4:2:0 formats (`dm_420_8`, `dm_420_10`, `dm_420_12`) and equal to luma otherwise.
- `ForceSingleDPP` overwrites the DPP/ODM-selected widths with single-DPP widths.

`CalculateExtraLatency()` returns urgent extra latency in time units:

- It calls `CalculateExtraLatencyBytes()` and adds fixed round-trip/ARB delay converted by `DCFCLK`.
- The byte component is divided by `ReturnBW`.

`CalculateExtraLatencyBytes()` returns the bytes that must be covered by extra latency:

- It always includes `ReorderingBytes` plus pixel and metadata chunk bytes for active DPPs.
- If GPUVM is enabled, it adds per-plane DPTE group bytes scaled by number of DPPs, host-VM dynamic level expansion, and host VM inefficiency.
- Host VM dynamic levels are derived from `HostVMMinPageSize`: full max levels below 2 KiB, one fewer below 1 MiB, and two fewer otherwise.

`CalculateUrgentLatency()` returns the maximum of three urgent latency classes, optionally adjusted by a fabric-clock component.

`UseMinimumDCFCLK()` mutates `mode_lib->vba.DCFCLKState[i][j]` for every voltage state and two DPP-combine modes:

- Uses `v->PercentOfIdealFabricAndSDPPortBWReceivedAfterUrgLatency` as `NormalEfficiency`.
- Computes average-bandwidth and peak-prefetch DCFCLK requirements from existing `vba_vars_st` fields.
- Accounts for VM, host VM, immediate flip, metadata rows, prefetch lines, dynamic metadata timing, wait time, urgent latency, return bus width, and per-plane DPP counts.
- Stores `min(v->DCFCLKPerState[i], 1.05 * max(average_required, peak_required))`.

`CalculateUnboundedRequestAndCompressedBufferSize()` derives:

- `*UnboundedRequestEnabled`, using `UnboundedRequest()`.
- `*CompressedBufferSizeInkByte`, using either actual active DPP DET allocation when unbounded requests are enabled or max-DPP allocation otherwise, then scaling by `CompressedBufferSegmentSizeInkByteFinal / 64`.

`UnboundedRequest()` is a policy predicate:

- Enabled only when unbounded requesting is not disabled, total active DPP count is exactly one, and there are no chroma planes.
- For `dm_unbounded_requesting_edp_only`, output must be `dm_edp`.

## Control Flow

The visible `CalculateSwathAndDETConfiguration()` tail is a per-plane loop. It compares rounded maximum/minimum luma and chroma swath byte sizes against half of the local DET allocation. The branch preference is max/max if it fits, then min-luma/max-chroma for luma-heavy demand, then max-luma/min-chroma for chroma-heavy demand, and finally min/min. After the swath height decision, a scoped block rounds DET size up to a 64 KiB boundary and assigns luma/chroma DET buffers before validating viewport support.

`CalculateSwathWidth()` is also per-plane. It first chooses single-DPP width from viewport width for normal scan or viewport height for vertical scan. It then resolves the main plane's ODM mode through `BlendingAndTiming[]`, applies ODM 4:1 or 2:1 clipping, otherwise halves width for two DPPs, then optionally restores single-DPP mode. The second half switches on scan direction to use block height as maximum swath height for normal scan or block width for vertical scan, and aligns upper-bound luma/chroma swath width against surface dimensions.

`CalculateExtraLatency()` is a thin wrapper around `CalculateExtraLatencyBytes()`. `CalculateExtraLatencyBytes()` has a host-VM-level selection branch, a base byte calculation, and a GPUVM-only plane loop.

`UseMinimumDCFCLK()` has nested loops over SoC voltage states `i`, DPP-combine index `j`, and active planes `k`. For each state/mode pair it computes total prefetch flip DPTE row bandwidth, copies per-plane DPP counts, computes average bandwidth, estimates extra latency cycles, then evaluates per-plane peak prefetch needs. Dynamic metadata planes invoke `CalculateVupdateAndDynamicMetadataParameters()` and may raise the per-plane peak requirement or force it to the state limit. A second per-plane pass checks whether VM/page-table/startup timing leaves enough room; if not, peak DCFCLK is forced to the state limit.

`CalculateUnboundedRequestAndCompressedBufferSize()` is straight-line except for the ternary choosing active-DPP versus max-DPP DET subtraction. `UnboundedRequest()` is a two-step predicate with an additional eDP-only policy gate.

## State And Data Effects

- Most helpers are `static` and side-effect free except through output pointer/array parameters.
- `CalculateSwathAndDETConfiguration()` writes swath heights, DET buffer sizes, and viewport-support flags supplied by callers.
- `CalculateSwathWidth()` writes swath width arrays, maximum swath height arrays, and luma/chroma upper-bound arrays. It treats `BytePerPixY` as unused in this implementation.
- `CalculateExtraLatency()`, `CalculateExtraLatencyBytes()`, and `CalculateUrgentLatency()` return calculated scalar values and do not mutate global state.
- `UseMinimumDCFCLK()` directly reads and writes the large `mode_lib->vba` state object. Its primary visible mutation is `v->DCFCLKState[i][j]`; all other local arrays are temporary stack state.
- `CalculateUnboundedRequestAndCompressedBufferSize()` writes two caller-provided output pointers.
- Debug-only `dml_print()` calls expose intermediate values when `__DML_VBA_DEBUG__` is defined.

## Dependencies

The chunk depends on DML enums, constants, and math helpers declared earlier or in included headers:

- Enums/classes: `source_format_class`, `scan_direction_class`, `odm_combine_mode`, `dm_swizzle_mode`, `unbounded_requesting_policy`, `output_encoder_class`.
- Format and policy values such as `dm_vert`, `dm_420_8`, `dm_420_10`, `dm_420_12`, `dm_odm_combine_mode_4to1`, `dm_odm_combine_mode_2to1`, `dm_unbounded_requesting_disable`, `dm_unbounded_requesting_edp_only`, and `dm_edp`.
- DML math helpers/macros: `dml_min`, `dml_max`, `dml_max3`, `dml_ceil`, `dml_floor`, `dml_round`.
- Array bounds constants: `DC__NUM_DPP__MAX` and `DC__VOLTAGE_STATES`.
- Latency constant `__DML_ARB_TO_RET_DELAY__`.
- `UseMinimumDCFCLK()` additionally depends on `struct display_mode_lib`, `struct vba_vars_st`, `CalculateTWait()`, and `CalculateVupdateAndDynamicMetadataParameters()`.

Visible call sites elsewhere in this file show these helpers are used in both main calculation paths and state-support loops. For example, `CalculateSwathWidth()` is called directly earlier and through `CalculateSwathAndDETConfiguration()`; latency helpers feed urgent latency and DCFCLK calculations; unbounded request sizing feeds compressed buffer and stutter-efficiency logic.

## Risks And Invariants

- The requested chunk starts mid-function. Correct interpretation of lines 6776-6816 requires earlier values for `MaximumSwathHeightY/C`, `MinimumSwathHeightY/C`, rounded swath byte sizes, `DETBufferSizeInKByte`, and prior `CalculateSwathWidth()` outputs.
- Many loops index arrays by `NumberOfActivePlanes`; callers must guarantee all per-plane arrays are at least that long and bounded by `DC__NUM_DPP__MAX` where local temporary arrays are used.
- `UseMinimumDCFCLK()` divides by values such as `NormalEfficiency`, `ReturnBusWidth`, `NoOfDPPState[k]`, `PixelClock[k]`, `ReadBandwidthLuma[k] + ReadBandwidthChroma[k]`, and `PrefetchPixelLinesTime[k]`. The function assumes upstream validation prevents zero or nonsensical values.
- DET size arithmetic mixes integer, unsigned integer, and double values. Rounding to 64 KiB and 1 KiB boundaries is part of the hardware model; changing types or rounding helpers could alter support decisions.
- The `CalculateSwathWidth()` ODM resolution uses `BlendingAndTiming[k]` to inherit another plane's ODM mode. Incorrect blend/timing mappings can affect swath width for dependent planes.
- In `UseMinimumDCFCLK()`, `v->ImmediateFlipRequirement[0]` is used as a global branch condition rather than checking every plane. That may be intentional model behavior, but it is a cross-chunk invariant to verify against surrounding setup code.
- `CalculateUnboundedRequestAndCompressedBufferSize()` can compute a negative compressed buffer size if return buffer budget is smaller than reserved DET allocation; visible code does not clamp it here.

## Unresolved Cross-Chunk References

- The beginning of `CalculateSwathAndDETConfiguration()` is outside the requested range and defines the minimum swath-height rules and rounded swath-size inputs consumed by this chunk.
- Function prototypes, enum definitions, constants, and helper math implementations are outside this chunk.
- Main callers that populate `vba_vars_st` fields and consume `DCFCLKState`, swath dimensions, DET sizes, urgent latency, and compressed-buffer outputs are outside this range.
- The full validation path for active plane count, nonzero bandwidth/clock inputs, DPP counts, and return buffer sizing is not visible here.
- Test coverage or golden model comparisons for DML 3.1 calculations are outside this source range.

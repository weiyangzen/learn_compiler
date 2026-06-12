# Chunk Research: chunk_cb8eb95408bd_0002

Source: `sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c` lines 6841-7367

## Scope

This chunk starts inside the per-plane loop of `CalculateSwathAndDETConfiguration()`, then defines several static helper APIs used by the display mode bandwidth and watermark calculations:

- Tail of `CalculateSwathAndDETConfiguration()` at lines 6841-6907.
- `CalculateSwathWidth()` at lines 6909-7030.
- `CalculateExtraLatency()` at lines 7032-7079.
- `CalculateExtraLatencyBytes()` at lines 7081-7117.
- `CalculateUrgentLatency()` at lines 7119-7134.
- `UseMinimumDCFCLK()` at lines 7136-7296.
- `CalculateUnboundedRequestAndCompressedBufferSize()` at lines 7298-7328.
- `UnboundedRequest()` at lines 7330-7338.
- `CalculateMaxVStartup()` at lines 7340-7367.

## APIs and Data Flow

`CalculateSwathAndDETConfiguration()` consumes format, tiling, scan direction, viewport/surface geometry, block dimensions, ODM/DPP split state, and DET limits. The visible part computes rounded luma/chroma swath byte sizes, chooses final `SwathHeightY[k]` and `SwathHeightC[k]`, splits the effective DET buffer between Y and C, and updates `ViewportSizeSupportPerPlane[k]` plus the aggregate `*ViewportSizeSupport`.

`CalculateSwathWidth()` is a pure output-filling helper for per-plane swath geometry. It writes `SwathWidthSingleDPPY`, `SwathWidthSingleDPPC`, `SwathWidthY`, `SwathWidthC`, `MaximumSwathHeightY`, `MaximumSwathHeightC`, `swath_width_luma_ub`, and `swath_width_chroma_ub`. It derives base swath width from viewport width for normal scan and viewport height for vertical scan. It then adjusts luma width for ODM 4:1, ODM 2:1, or two-DPP splitting, halves chroma width for 4:2:0 formats, and finally applies `ForceSingleDPP` if requested.

`CalculateExtraLatency()` wraps `CalculateExtraLatencyBytes()` and converts byte/cycle components into a latency value: `(RoundTripPingLatencyCycles + __DML_ARB_TO_RET_DELAY__) / DCFCLK + ExtraLatencyBytes / ReturnBW`.

`CalculateExtraLatencyBytes()` builds a byte budget from reordering bytes, active DPP pixel chunks, DCC metadata chunks, and optional GPUVM DPTE group fetches. When both GPUVM and HostVM are enabled, it computes `HostVMDynamicLevels` from host page size thresholds of 2048 bytes and 1048576 bytes. With GPUVM enabled, each active plane contributes `NumberOfDPP[k] * dpte_group_bytes[k] * (1 + 8 * HostVMDynamicLevels) * HostVMInefficiencyFactor`.

`CalculateUrgentLatency()` returns the maximum of the three urgent latency inputs, then optionally applies a fabric-clock adjustment term. The prototype names the last argument `FabricClockSingle`, while the definition names it `FabricClock`; this is only a parameter-name mismatch.

`UseMinimumDCFCLK()` mutates `mode_lib->vba.DCFCLKState[i][j]` for each SOC voltage state `i` and MPC-combine selector `j`. It uses many previously calculated `vba_vars_st` arrays: active DPP counts, row byte counts, bandwidth totals, prefetch lines, swath upper bounds, VM/page-table settings, dynamic metadata settings, VStartup limits, clocks, and latency constants. Its result is clamped by `v->DCFCLKPerState[i]` and includes a 5 percent margin over the max of average-bandwidth and peak-bandwidth requirements.

`CalculateUnboundedRequestAndCompressedBufferSize()` computes `*UnboundedRequestEnabled` by calling `UnboundedRequest()`, rounds DET buffer size up to a 64 KB quantum, subtracts either active-DPP or max-DPP DET reservation from `ConfigReturnBufferSizeInKByte`, and scales the remainder by `CompressedBufferSegmentSizeInkByteFinal / 64`.

`UnboundedRequest()` enables unbounded requesting only when policy is not disabled, total active DPP is exactly one, and there are no chroma planes. The `dm_unbounded_requesting_edp_only` policy further requires `Output == dm_edp`.

`CalculateMaxVStartup()` computes a maximum VStartup line count from VBlank timing, line time, interlace mode, default nominal blanking in microseconds, and writeback delay. It caps the result at 1023.

## Control Flow

The visible `CalculateSwathAndDETConfiguration()` tail selects minimum swath heights using branches established before line 6841, then computes max/min rounded swath byte sizes. For `dm_420_10`, luma and chroma rounded swath byte sizes are additionally rounded up to 256-byte boundaries. The chosen swath height combination prefers max Y plus max C if half the DET buffer can hold both, then reduces either Y or C when one dominates by the `1.5` ratio heuristic, otherwise falls back to both minimum heights. DET allocation is full Y for no chroma, half Y/half C when Y is not more than `1.5 * C`, otherwise two-thirds Y and one-third C.

`CalculateSwathWidth()` loops planes, then loops over planes again to find the main plane's ODM combine mode through `BlendingAndTiming[k]`. After width and chroma derivation, it computes surface upper bounds and swath upper bounds differently for normal versus vertical scan. For normal scan it uses block heights as maximum swath heights and rounds widths by block widths; for vertical scan it uses block widths as maximum swath heights and rounds against surface heights/block heights.

`UseMinimumDCFCLK()` has three nested stages per state/combine pair. First it accumulates `TotalMaxPrefetchFlipDPTERowBandwidth` and snapshots `NoOfDPPState`. Second it computes average bandwidth, extra latency bytes/cycles, and per-plane peak prefetch DCFCLK requirements. Third it sums per-plane peak values and enforces additional VM/prefetch timing constraints before assigning `v->DCFCLKState[i][j]`.

Within `UseMinimumDCFCLK()`, dynamic metadata creates a secondary timing path. If `v->DynamicMetadataEnable[k]` is true, the helper calls `CalculateVupdateAndDynamicMetadataParameters()` and ensures urgent extra latency fits in the remaining metadata timing window; otherwise the per-plane peak DCFCLK requirement is forced to the full state DCFCLK.

## State and Side Effects

The chunk has no heap allocation and no external I/O except debug printing under `__DML_VBA_DEBUG__` and one unconditional `dml_print()` in the earlier `CalculateVMAndRowBytes()` dependency, outside this chunk.

Primary side effects are writes through output arrays/pointers:

- Swath/DET outputs: `SwathHeightY`, `SwathHeightC`, `DETBufferSizeY`, `DETBufferSizeC`, `ViewportSizeSupportPerPlane`, `*ViewportSizeSupport`, and the `CalculateSwathWidth()` geometry outputs.
- Latency helpers return scalar `double` values without mutating inputs.
- `UseMinimumDCFCLK()` writes only `v->DCFCLKState[i][j]` in this chunk, but it depends on a large amount of prior `mode_lib->vba` state.
- `CalculateUnboundedRequestAndCompressedBufferSize()` writes `*UnboundedRequestEnabled` and `*CompressedBufferSizeInkByte`.
- `CalculateMaxVStartup()` returns a scalar `unsigned int`.

## Dependencies

Local math helpers and constants used here include `dml_min`, `dml_max`, `dml_max3`, `dml_ceil`, `dml_floor`, `dml_round`, `__DML_ARB_TO_RET_DELAY__`, `DC__NUM_DPP__MAX`, and `DC__VOLTAGE_STATES`.

Enums and structures referenced include `source_format_class`, `scan_direction_class`, `dm_swizzle_mode`, `odm_combine_mode`, `unbounded_requesting_policy`, `output_encoder_class`, `display_mode_lib`, and `vba_vars_st`.

Important helper dependencies defined elsewhere in the same file include:

- `CalculateTWait()`, called by `UseMinimumDCFCLK()`.
- `CalculateVupdateAndDynamicMetadataParameters()`, called by `UseMinimumDCFCLK()`.
- `CalculateVMAndRowBytes()`, which establishes `dpte_group_bytes` and row-byte state consumed by `CalculateExtraLatencyBytes()` and `UseMinimumDCFCLK()`.
- Upstream call sites around lines 2510, 2571, 2948, 5104, 5132, 5240, and 5433 feed these helpers with populated `vba_vars_st` fields.

## Risks and Edge Cases

Several calculations divide by values assumed nonzero: `DCFCLK`, `ReturnBW`, `NormalEfficiency`, `v->ReturnBusWidth`, `NoOfDPPState[k]`, `v->PixelClock[k]`, `PrefetchPixelLinesTime[k]`, `v->ReadBandwidthLuma[k] + v->ReadBandwidthChroma[k]`, and `line_time_us`. This chunk does not guard those denominators, so validity depends on earlier mode validation and initialization.

The DET and compressed-buffer calculations mix integer and floating-point arithmetic. `actDETBufferSizeInKByte` is a `double`, while `DETBufferSizeY/C` and `CompressedBufferSizeInkByte` are integer outputs. Assignments therefore truncate after arithmetic. `CalculateUnboundedRequestAndCompressedBufferSize()` also permits a negative compressed buffer intermediate if return-buffer capacity is smaller than the reserved DET footprint.

`CalculateMaxVStartup()` uses unsigned arithmetic for `vblank_actual = VTotal - VActive` and for the non-interlace return path. If invalid timing makes `VTotal < VActive`, or if writeback delay consumes more than `vblank_size`, unsigned underflow can produce a large value that is then capped to 1023 rather than reported as invalid.

The swath support check uses minimum rounded swath sizes against half the rounded DET buffer, plus maximum swath-width limits. It does not directly verify that the selected non-minimum combination fits after DET Y/C partitioning; it relies on the selection logic and partition heuristic to maintain consistency.

`UseMinimumDCFCLK()` uses `v->ImmediateFlipRequirement[0]` as a global condition when choosing DPTE bandwidth and adding peak DPTE bandwidth. If immediate flip requirements vary per plane, that coupling is resolved outside this chunk or is an intentional model simplification.

## Unresolved Cross-Chunk References

The start of `CalculateSwathAndDETConfiguration()` before line 6841 determines the exact minimum swath height branch context and the function's complete caller contract. This chunk only sees the tail of that function.

The definitions of `vba_vars_st`, enum values, and clock/bandwidth units are outside this chunk. Interpreting whether byte, KB, cycle, and microsecond conversions are dimensionally consistent requires those declarations and surrounding DML conventions.

`CalculateVMAndRowBytes()` outside this chunk determines `dpte_group_bytes`, `PDEAndMetaPTEBytesPerFrame`, `DPTEBytesPerRow`, `MetaRowBytes`, and related row bandwidth values that dominate the latency and minimum-DCFCLK paths here.

The prefetch support loop before the unbounded-request call and the watermark/performance calculations after `UseMinimumDCFCLK()` consume this chunk's outputs. Full behavioral impact of `DCFCLKState`, compressed buffer size, and maximum VStartup requires those adjacent chunks.

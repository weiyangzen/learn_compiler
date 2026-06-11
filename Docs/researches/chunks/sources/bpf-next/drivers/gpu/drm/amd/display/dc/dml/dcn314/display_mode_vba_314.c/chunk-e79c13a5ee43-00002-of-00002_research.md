## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`

This chunk is a bandwidth/latency sizing slice of the DCN3.14 display-mode model. It computes per-plane swath geometry and DET usage, derives extra/urgent latency terms, chooses a minimum `DCFCLK` per voltage state, and calculates unbounded-request/compressed-buffer behavior plus `MaxVStartup`. The code is heavily array-driven: each plane `k` is evaluated through format, scan direction, DPP count, ODM combine mode, viewport/surface dimensions, and VM/prefetch metadata.

Important symbols and configuration visible here:
- `CalculateSwathWidth(...)`: derives `SwathWidth{Y,C}`, `SwathWidthSingleDPP{Y,C}`, `MaximumSwathHeight{Y,C}`, and aligned UB widths `swath_width_{luma,chroma}_ub`. It branches on `SourceScan`, subsampled formats (`dm_420_*`), `ODMCombineEnabled`, `DPPPerPlane`, and `ForceSingleDPP`.
- The preceding DET-sizing block chooses min/max swath heights and splits `DETBufferSize{Y,C}` using hard thresholds such as half-buffer fit, `1.5x` Y/C ratio, 256-byte rounding for `dm_420_10`, and 64 KB DET granularity via `dml_ceil(..., 64)`.
- `CalculateExtraLatency(...)` and `CalculateExtraLatencyBytes(...)`: add round-trip latency plus return-bus delay, reordering bytes, chunk sizes, DCC meta traffic, and GPUVM/HostVM page-table overhead. Host VM depth is reduced as `HostVMMinPageSize` grows.
- `CalculateUrgentLatency(...)`: selects the max of three urgent-latency cases, with optional fabric-clock adjustment.
- `UseMinimumDCFCLK(...)`: core state-space evaluator over SoC states `i` and two sub-states `j`; combines average-bandwidth and peak-prefetch constraints, VM overhead, dynamic metadata timing, and startup limits to clamp `v->DCFCLKState[i][j]`.
- `CalculateUnboundedRequestAndCompressedBufferSize(...)` and `UnboundedRequest(...)`: enable unbounded requesting only for a single active DPP with no chroma, optionally restricted to eDP.
- `CalculateMaxVStartup(...)`: converts vblank budget to a capped startup line count, accounting for interlace and writeback delay.

Dependencies and integration role:
- Relies on DML helpers/macros: `dml_min/max/max3/floor/ceil/round`, `dml_print`, `__DML_ARB_TO_RET_DELAY__`, `noinline_for_stack`.
- Consumes many enums and shared model structures: `source_format_class`, `scan_direction_class`, `odm_combine_mode`, `output_encoder_class`, `unbounded_requesting_policy`, and `struct display_mode_lib::vba`.
- Calls into other timing/model helpers not shown here, notably `CalculateTWait(...)` and `CalculateVupdateAndDynamicMetadataParameters(...)`.
- The code is clearly downstream of earlier population of per-plane/per-state arrays and upstream of final display-mode support decisions such as viewport support and chosen DCFCLK state.

Risks and study notes:
- Rounding/alignment policy is critical and nontrivial: 64 KB DET rounding, 256-byte 4:2:0 10-bit swath rounding, 1024-byte floor, and repeated int/double conversions can shift boundary decisions.
- Several hardcoded heuristics deserve attention when validating behavior: `1.5` Y/C threshold, `15.75 * HTotal / PixelClock` in DPTE bandwidth, `1.05` guardband on final `DCFCLKState`.
- Array-index coupling is dense; correctness depends on every per-plane array sharing the same indexing and state dimensions.
- `UseMinimumDCFCLK(...)` mixes average-bandwidth and peak-prefetch models; if studying call flow, trace `PrefetchLines*`, `DPTEBytesPerRow`, `MetaRowBytes`, `MaximumVStartup`, and VM settings first.
- `CalculateUnboundedRequestAndCompressedBufferSize(...)` subtracts reserved DET from `ConfigReturnBufferSizeInKByte`; if caller inputs are inconsistent, resulting compressed buffer sizing could become marginal or invalid, so caller-side constraints matter.

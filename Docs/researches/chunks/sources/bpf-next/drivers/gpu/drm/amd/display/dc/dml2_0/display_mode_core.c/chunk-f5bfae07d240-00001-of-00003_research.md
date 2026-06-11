## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`

**Purpose:** Internal AMD DML core for mode validation and pipeline sizing. This chunk covers the math-heavy middle of the pipeline: pixel/block geometry, DCC/VM row sizing, prefetch scheduling, immediate-flip timing, watermark/stutter analysis, MALL usage, output-link selection, and ODM/DPP partitioning.

**Important symbols/configuration:**
- File-local helpers are all `static`; this is an implementation unit, not an external API surface.
- Key macros/constants here: `DML2_MAX_FMT_420_BUFFER_WIDTH`, `TB_BORROWED_MAX`, `DML_MAX_VSTARTUP_START`.
- Debug/porting knobs: `__DML_VBA_DEBUG__` gates verbose trace logging; `__DML_VBA_ALLOW_DELTA__` exposes VBA-delta compatibility code paths.
- Scratch structs like `display_mode_lib_scratch_st` and `*_locals_st` are used to avoid giant stack frames and to stage intermediate calculations across large helpers.
- Core numeric types/helpers come from DML headers: `dml_uint_t`, `dml_float_t`, `dml_bool_t`, `dml_round`, `dml_ceil`, `dml_floor`, `dml_log2`, `dml_max*`, `dml_min*`, `dml_is_vertical_rotation`.

**Visible functional clusters:**
- **Compression / link timing:** `dscceComputeDelay`, `dscComputeDelay`, `TruncToValidBPP`, `CalculateOutputLink`, `RequiredDTBCLK`, `CalculateODMMode`, `CalculateRequiredDispclk` compute DSC latency, legal output BPP, required link mode/rate, and pipe combining strategy.
- **Surface layout / request geometry:** `CalculateBytePerPixelAndBlockSizes`, `CalculateDCCConfiguration`, `CalculatePrefetchSourceLines`, `CalculateVMAndRowBytes`, `CalculateSwathWidth`, `CalculateSwathAndDETConfiguration`, `CalculateDETBufferSize`, `CalculateMaxDETAndMinCompressedBufferSize` translate format/tiling/rotation into swath sizes, DET sizes, DCC block sizes, PTE/meta row dimensions, and request granularities.
- **Latency / prefetch / bandwidth:** `CalculatePrefetchSchedule`, `CalculateTWait`, `CalculatePrefetchMode`, `CalculateRowBandwidth`, `CalculateFlipSchedule`, `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateUrgentBurstFactor`, `CalculatePixelDeliveryTimes`, `CalculateDCFCLKDeepSleep`, `UseMinimumDCFCLK`, `CalculateExtraLatency*`, `CalculateUrgentLatency` turn geometry into fetch windows and required clocks/bandwidth.
- **Power-management / residency:** `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateStutterEfficiency`, `CalculateSurfaceSizeInMall`, `CalculateVMRowAndSwath` decide whether DRAM/FCLK changes, stutter, sub-viewport/full-frame MALL, and static-screen residency are supportable.

**Dependencies / integration role:**
- Depends directly on `display_mode_core.h`, `display_mode_util.h`, `display_mode_lib_defines.h`, and `dml_assert.h`.
- Consumes many enums from those headers: source/output formats, tiling, rotation, output encoder/link rates, MALL policies, ODM modes, DSC enable modes, prefetch policies.
- Operates on per-plane/per-pipe arrays and `myPipe[]` state, so this file is a central reducer from display configuration inputs to “support / required clocks / buffer programming” outputs used by the wider DCN mode-validation flow.

**Risks / things to watch:**
- Heavy reliance on magic constants and hand-derived formulas means correctness is tied to hardware assumptions; many branches encode undocumented architectural rules.
- Float math plus repeated ceil/floor/quarter-line rounding can create edge-case behavior around thresholds, especially for prefetch and watermark support decisions.
- Several helpers use large parameter lists and in/out pointers; misordered arguments would be hard to detect.
- `CalculatePrefetchSchedule` has many failure paths collapsed into `MyError`, so root-cause visibility depends on debug logging.
- Visible porting artifact: inside `#ifdef __DML_VBA_ALLOW_DELTA__`, `DynamicMetadataEnable` is referenced bare rather than through `p->...`; that block deserves scrutiny if enabled.
- Visible logic concern: in `CalculateVMRowAndSwath`, `PTEBufferModeOverrideEn/Val` is assigned and then immediately overwritten by the default expression, so the override appears ineffective in this chunk.

**Study notes:**
- Read this chunk as a staged pipeline: format/tiling -> swath/DET sizing -> VM/PTE/meta rows -> prefetch/flip schedule -> watermarks/stutter -> output link / ODM decisions.
- `CalculatePrefetchSchedule` is a key hub: it ties together dynamic metadata timing, VM/PTE fetch times, scaler delay, and line-budget feasibility.
- `CalculateVMAndRowBytes` and `CalculateSwathAndDETConfiguration` are foundational; many later bandwidth and support calculations assume their outputs are correct.
- When tracing a mode-validation issue, start from per-surface geometry (`SwathWidth*`, `dpte_row_*`, `MetaRowByte`, `PixelPTEBytesPerRow`) before examining higher-level support booleans.

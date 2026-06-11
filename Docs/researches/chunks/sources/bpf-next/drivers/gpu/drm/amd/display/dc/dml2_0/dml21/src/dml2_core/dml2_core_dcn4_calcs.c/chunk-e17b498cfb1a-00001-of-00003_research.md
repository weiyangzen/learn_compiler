## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c` (chunk 1/3)

**Purpose:** This chunk is the utility-heavy front half of the DCN4 DML2 calculation engine. It converts display plane/stream configuration plus SoC/QoS inputs into low-level scheduling and sizing terms: swath dimensions, DET/compressed-buffer allocation, VM/PTE/meta row costs, mcache/MALL usage, urgent/average bandwidth, ODM/DSC/link decisions, deep-sleep clocks, and prefetch timing inputs.

**Important symbols/configuration:**
- File-local constants set hardware/model assumptions: `DML2_MAX_FMT_420_BUFFER_WIDTH`, `DML_MAX_NUM_OF_SLICES_PER_DSC`, `DML_MAX_COMPRESSION_RATIO`, `DML_MAX_VSTARTUP_START`, `ALLOW_SDPIF_RATE_LIMIT_PRE_CSTATE`.
- String helpers `dml2_core_internal_bw_type_str` and `dml2_core_internal_soc_state_type_str` support verbose tracing.
- Macro-generated accessors (`dml_get_per_pipe_var_func`, `dml_get_per_plane_var_func`, `dml_get_var_func`) expose fields from the internal mode-lib state without duplicating boilerplate.
- Core helper families visible here:
  - Format/tiling geometry: `dml_is_420`, `dml_get_tile_block_size_bytes`, `dml_get_gfx_version`, `CalculateBytePerPixelAndBlockSizes`.
  - Pipe/plane mapping and phantom-pipe handling: `dml_calc_pipe_plane_mapping`, `dml_is_phantom_pipe`, `dml_get_is_phantom_pipe`.
  - Swath/DET sizing: `CalculateSwathWidth`, `UnboundedRequest`, `CalculateDETBufferSize`, `CalculateSwathAndDETConfiguration`.
  - VM/DCC/meta math: `CalculateHostVMDynamicLevels`, `CalculateVMAndRowBytes`, `CalculateDCCConfiguration`, `CalculateVMRowAndSwath`.
  - MALL/mcache/tdlut: `CalculateMALLUseForStaticScreen`, `CalculateSurfaceSizeInMall`, `calculate_mcache_row_bytes`, `calculate_mcache_setting`, `calculate_tdlut_setting`.
  - Bandwidth/QoS: `dml_get_return_bandwidth_available`, `calculate_bandwidth_available`, `calculate_avg_bandwidth_required`, `get_urgent_bandwidth_required`, `CalculateUrgentLatency`, `CalculateTripToMemory`, `CalculateMetaTripToMemory`, `CalculateExtraLatency`.
  - Output/link/ODM/DSC: `TruncToValidBPP`, `CalculateRequiredDispclk`, `DecideODMMode`, `ValidateODMMode`, `CalculateODMMode`, `CalculateOutputLink`, `RequiredDTBCLK`, `DSCDelayRequirement`, `dscceComputeDelay`, `dscComputeDelay`.
  - Prefetch/timing support: `CalculatePrefetchSourceLines`, `CalculateVUpdateAndDynamicMetadataParameters`, `CalculateTarb`, `CalculateTWait`, start of `CalculatePrefetchSchedule`.

**Dependencies:** The chunk depends on DML internal structs/enums from `dml2_internal_shared_types.h`, public/internal calc declarations from `dml2_core_dcn4_calcs.h`, logging/assertion macros from `dml2_debug.h`, and float helpers like `math_ceil2`, `math_floor2`, `math_round`, `math_log`, `math_min/max*` from `lib_float_math.h`. Inputs are dominated by `dml2_display_cfg`, plane/stream descriptors, SoC QoS tables, and scratch/local structs used to avoid stack blowups.

**Integration role:** This is not policy/UI code; it is the numeric core the AMD display driver uses to decide whether a mode is supportable and how to program buffers/clocks/pipe topology. Many helpers feed later support bits such as `ViewportSizeSupport`, `PTEBufferSizeNotExceeded`, `DCCMetaBufferSizeNotExceeded`, `ExceededMALLSize`, urgent/average BW checks, DSC/FEC requirements, and prefetch feasibility.

**Risks:**
- Many paths hard-assert on unsupported enum combinations (`DML_ASSERT(0)`), so format/swizzle/page-size expansion is brittle.
- Heavy float math plus repeated ceil/floor/round conversions makes off-by-one and threshold behavior important, especially for DET splits, swath widths, DSC delay, VM row widths, and link BPP truncation.
- Phantom-pipe, HostVM, one-row-per-frame, iMALL, and forced-override paths materially change resource accounting; regressions are likely if these modes are touched without full coverage.
- Some comments explicitly flag gaps or model drift (`FIXME_STAGE2`, `FIXME_DCN4`, “VBA_DELTA”), so this code is partly hand-aligned against older VBA logic rather than purely derived.
- `CalculatePrefetchSchedule` is only partially visible in this chunk, so downstream use of the computed timing terms is incomplete here.

**Study notes:**
- Read this file as a pipeline: format/tiling geometry -> swath/DET -> VM/meta rows -> bandwidth/latency -> ODM/link/DSC -> prefetch schedule.
- The most central data structures in this chunk are the per-plane/per-pipe arrays carried through scratch params; following `k`-indexed arrays is more useful than reading helpers in isolation.
- For debugging real mode-support failures, `dml2_print_mode_support_info` and the pervasive `DML_LOG_VERBOSE` calls are first-class instrumentation, not noise.
- If continuing into later chunks, focus on callers that assemble `myPipe[]`, `mode_lib->mp`, and final `support` bits, because this chunk mostly defines the computational primitives those higher-level passes consume.

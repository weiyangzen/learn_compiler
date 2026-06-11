# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c/chunk-f5bfae07d240-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c/chunk-f5bfae07d240-00002-of-00003_research.md` |
| 3 | 524288-547375 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c/chunk-f5bfae07d240-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f5bfae07d240-00001-of-00003`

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

### Chunk 2: `chunk-f5bfae07d240-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`

This chunk is the core DML decision engine for AMD display mode validation and programming. It computes per-plane clocking, swath/DET/VM metadata needs, urgent/prefetch/immediate-flip bandwidth, MALL usage, DSC delay, vstartup limits, watermarks, and final support booleans. The visible code contains both the support-time pipeline (`dml_core_mode_support`, `dml_prefetch_check`) and the programming-time pipeline (`dml_core_mode_programming`), with many helper calculators feeding `mode_lib->ms`, `mode_lib->mp`, and scratch structs.

Important symbols and configuration:
- `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`: derive per-surface and global DPPCLK from scaling ratios, taps, pixel clock, DPP split count, and DFS/downspread rules.
- `dml_get_return_bw_mbps*`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateImmediateFlipBandwithSupport`: model return-path bandwidth under urgent, prefetch, VM, and flip traffic.
- `DSCDelayRequirement`: computes backend DSC delay from ODM mode, slice count, output format/encoder, and backend/frontend clocks.
- `CalculateMaxVStartup`, `MicroSecToVertLines`: convert timing/writeback latency into vstartup bounds, including interlace/PTIO handling and a capped nominal vblank policy.
- `dml_prefetch_check`: iterates over two state variants (`j < 2`), sweeps prefetch mode and `MaxVStartup`, then validates prefetch, dynamic metadata, VRatio, immediate flip, and DRAM/FCLK watermark support.
- `dml_core_mode_support`: large top-level validator that builds all support flags, chooses DPP/MPC/ODM/DSC topology, computes per-state clocks/bandwidth, runs prefetch/watermark checks, and selects `MaximumMPCCombine`.
- `dml_core_mode_programming`: recomputes the chosen hardware/programming values and emits concrete watermarks, TTU timing, stutter efficiency, DCC config, vstartup placement, and flip scheduling.
- Policy/config inputs are heavily driven by `mode_lib->ms.policy`, `mode_lib->ms.ip`, `mode_lib->ms.soc`, `mode_lib->ms.state`, and `mode_lib->ms.cache_display_cfg`.

Dependencies and integration role:
- This code is mostly orchestration around external calculators such as `CalculateSwathAndDETConfiguration`, `CalculateVMRowAndSwath`, `CalculatePrefetchSchedule`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateOutputLink`, `CalculateODMMode`, `CalculateUrgentLatency`, `CalculateExtraLatency`, `CalculateFlipSchedule`, and `CalculateStutterEfficiency`.
- It depends on a dense shared-state model: cached input config, per-state arrays, support/result arrays, and scratch parameter structs. Many outputs are copied between “support” and “programming” phases rather than recomputed from first principles elsewhere.
- The chunk is ABI/tooling-relevant because it determines final hardware programming knobs: clocks, DPP counts, ODM mode, DSC/FEC enablement, watermarks, prefetch windows, immediate-flip support, and MALL usage.

Risks and sharp edges:
- Very stateful and mutation-heavy: many arrays are reused across phases and across the two `j` states, so ordering bugs are easy.
- Support and programming paths duplicate substantial logic; drift is already hinted by `VBA_DELTA` comments and the inline workaround comment `VBA_ERROR ... should use NoOfDpp here`.
- Heavy reliance on magic thresholds/macros: `255` DPPCLK quantization, VM/meta line limits `32/16`, `max_allowed_vblank_nom = 1023`, iteration cap `2500`, and max prefetch-ratio macros.
- Many calculations divide by clocks, totals, or bandwidth; bad upstream inputs would cascade badly.
- The nested feasibility logic around HostVM, MALL, immediate flip, DRAM/FCLK changes, and MPC combine is hard to reason about and likely regression-prone.

Study notes:
- Track the dataflow through `mode_lib->ms.cache_display_cfg` → helper calculators → `mode_lib->ms.support`/`mode_lib->mp`.
- Treat `j` as the two candidate combine/topology states and follow how `MaximumMPCCombine` selects the final one.
- Compare `dml_prefetch_check` with the similar loop inside `dml_core_mode_programming`; they solve nearly the same scheduling problem at different stages.
- Debug builds are first-class here: `__DML_VBA_DEBUG__` logging is extensive and likely essential for understanding failures.

### Chunk 3: `chunk-f5bfae07d240-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`

Partial chunk shows the control layer around DML mode evaluation/programming, plus a large generated getter API for exposing computed results from `mode_lib`.

- Purpose: this slice takes cached SoC/IP/policy/display inputs, selects a power-state bounding box, runs core support/programming routines, and exposes the resulting `ms`/`mp` fields through stable `dml_get_*` accessors.
- Visible prelude helper: the chunk begins at the end of a row/VM geometry helper. It derives per-plane byte/block/tile parameters from `CalculateBytePerPixelAndBlockSizes(...)`, picks luma vs chroma values via `is_plane1`, then calls `CalculateVMAndRowBytes(...)` only to obtain `dpte_row_height` and `meta_row_height`, discarding the rest through `dummy_integer[]`. That suggests the caller needs only row-height metadata, not the full VM request model.
- Important symbols: `dml_get_soc_state_bounding_box()` bounds-checks `state_idx` against `states->num_states`, logs, and `ASSERT(0)`s on invalid access. `cache_ip_soc_cfg()` snapshots `soc`, `ip`, `policy`, current/max state, and state indices into `mode_lib->ms`. `cache_display_cfg()` copies the provided display config into `mode_lib->ms.cache_display_cfg`.
- Important symbols: `fetch_socbb_params()` seeds `mode_lib->ms.SOCCLK`, `DRAMSpeed`, `FabricClock`, and `DCFCLK` from the selected state. The comment notes these are defaults and may later be overridden by minimum-required clock logic.
- Important symbols: `dml_mode_support()` is the public support entrypoint in this chunk. It caches inputs, fetches state clocks, calls `dml_core_mode_support(mode_lib)`, and returns the boolean result while leaving detailed outputs in `mode_lib->ms.support`/related state.
- Important symbols: `dml_mode_programming()` constructs a local `dml_clk_cfg_st` with `dcfclk_option`, `dispclk_option`, and all `dppclk_option[k]` forced to `dml_use_required_freq`, optionally primes support state with `dml_core_mode_support_partial(mode_lib)` when `call_standalone` is true, then runs `dml_core_mode_programming(mode_lib, &clk_cfg)`. Return value is `mode_lib->mp.PrefetchAndImmediateFlipSupported`, not a generic success flag.
- Important symbols: `mode_support_pwr_states()` linearly scans power states from `start_state_idx` to `end_state_idx` and returns the first supporting state through `lowest_state_idx`. `dml_mode_support_ex()` is a packed-parameter wrapper around that flow and copies `mode_lib->ms.support` into `out_evaluation_info` only on success.
- Important symbols: `dml_get_is_phantom_pipe()` maps `pipe_idx -> plane_idx` via `mode_lib->mp.pipe_plane[]` and checks whether cached `UseMALLForPStateChange[plane_idx]` equals `dml_use_mall_pstate_change_phantom_pipe`.
- Generated API surface: `dml_get_var_func` and `dml_get_per_surface_var_func` macro-expand a very large accessor set for global metrics (`wm_*`, `urgent_latency`, `dispclk_calculated`, `return_bw`, chunk sizes, etc.) and per-surface/pipe metrics (`dppclk_calculated`, prefetch/vblank delivery times, PTE/meta row heights, VStartup/VReady offsets, DET sizes, DCC block parameters, MALL usage, and buffer modes). This indicates this file is also the ABI-like readout layer for consumers of DML results.
- Dependencies visible in chunk: `CalculateBytePerPixelAndBlockSizes`, `CalculateVMAndRowBytes`, `dml_core_mode_support`, `dml_core_mode_support_partial`, `dml_core_mode_programming`, `dml_print`, `ASSERT`, and many fields of `struct display_mode_lib_st` (`ip`, `soc`, `policy`, `states`, `ms`, `mp`). Debug output is gated by `__DML_RQ_DLG_CALC_DEBUG__`.
- Integration role: callers appear expected to populate `mode_lib`, state tables, and `dml_display_cfg_st`, then use `dml_mode_support*()` to find a valid state and `dml_mode_programming()` to materialize programming values. Downstream code can then consume results only through getters instead of reaching directly into `ms`/`mp`.
- Risks: `cache_ip_soc_cfg()` assumes `mode_lib->states.num_states > 0`; otherwise `num_states - 1` underflows before `dml_get_soc_state_bounding_box()` is called. `mode_support_pwr_states()` and `dml_get_is_phantom_pipe()` rely on valid caller-supplied indices and on `pipe_plane[]` already being initialized consistently.
- Risks: `dml_mode_programming(call_standalone=true)` explicitly sets `ImmediateFlipSupport = 1` before partial support calculation; that is a notable assumption path and worth tracing if standalone programming can be invoked on marginal modes.
- Study notes: the macro-generated getter list is a good map of what the DML authors consider externally consumable outputs. For deeper tracing, follow where `mode_lib->ms.support`, `mode_lib->mp.*`, and `mode_lib->mp.pipe_plane[]` are written in the core support/programming routines, since this chunk is mostly orchestration and readout rather than the heavy math itself.

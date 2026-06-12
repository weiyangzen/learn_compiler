# Chunk Research: chunk_05156f524e7f_0003

Source: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`, lines 9980-10362

## Scope

This chunk is the final range of `display_mode_core.c`. It starts in the second half of `dml_core_get_row_heights()` and then defines the public DML2 mode-support and mode-programming entry points plus the exported getter functions declared in `display_mode_core.h`.

The range covers:

- Lines 9980-10059: tail of `dml_core_get_row_heights()`, selecting luma/chroma tiling geometry and calling `CalculateVMAndRowBytes()` to derive minimal DPTE and meta row heights.
- Lines 10061-10087: local cache helpers for selecting a SoC state bounding box and copying IP/SOC/policy inputs into `mode_lib->ms`.
- Lines 10089-10105: display configuration caching and initial SoC clock fetch from the selected state.
- Lines 10115-10135: `dml_mode_support()`, the public mode-support wrapper around `dml_core_mode_support()`.
- Lines 10147-10179: `dml_mode_programming()`, the public mode-programming wrapper around `dml_core_mode_programming()`.
- Lines 10181-10224: power-state search helper and `dml_mode_support_ex()`, which evaluates from a caller-provided start state to the maximum state and returns the lowest supported state.
- Lines 10226-10361: `dml_get_is_phantom_pipe()` and macro-generated getter implementations exposing calculated `mode_lib->ms` and `mode_lib->mp` values to wrapper code.

Line 10362 is the end of the source file.

## APIs And Data Contracts

- `dml_core_get_row_heights(dpte_row_height, meta_row_height, mode_lib, is_plane1, SourcePixelFormat, SurfaceTiling, ScanDirection, pitch, GPUVMMinPageSizeKBytes)`: exported utility declared in `display_mode_core.h`. In this chunk it finishes by deriving byte/block/macro-tile geometry, choosing the luma or chroma path with `is_plane1`, choosing the matching PTE buffer request capacity from `mode_lib->ip`, and returning only `*dpte_row_height` and `*meta_row_height`; all other `CalculateVMAndRowBytes()` outputs are discarded into a local dummy array.
- `dml_mode_support(mode_lib, state_idx, display_cfg)`: public wrapper. It copies global IP/SOC/policy inputs into `mode_lib->ms`, caches `display_cfg`, seeds `SOCCLK`, `DRAMSpeed`, `FabricClock`, and `DCFCLK` from the selected `state_idx`, then delegates the actual feasibility calculation to `dml_core_mode_support()`. The return value is the boolean result from that core routine.
- `dml_mode_programming(mode_lib, state_idx, display_cfg, call_standalone)`: public wrapper for programming-value calculation. It builds a local `struct dml_clk_cfg_st` that requests required frequencies for DCFCLK, DISPCLK, and every DPPCLK, caches the same input state as mode support, optionally runs a partial mode-support preparation path for standalone programming, then calls `dml_core_mode_programming()`. It returns `mode_lib->mp.PrefetchAndImmediateFlipSupported`.
- `dml_mode_support_ex(in_out_params)`: public parameter-struct API. It searches power states from `in_start_state_idx` through `mode_lib->states.num_states - 1`; on success it writes `out_lowest_state_idx` and copies `mode_lib->ms.support` into `*out_evaluation_info`.
- `dml_get_is_phantom_pipe(mode_lib, pipe_idx)`: maps `pipe_idx` through `mode_lib->mp.pipe_plane[]`, then returns whether the cached display config for that plane requested `dml_use_mall_pstate_change_phantom_pipe`.
- `dml_get_*` scalar getters: macro-generated functions returning values from `mode_lib->mp`, `mode_lib->ms`, or cached IP fields. Examples include watermarks, bandwidth, urgent latency, calculated clocks, chunk sizes, and immediate-flip byte totals.
- `dml_get_*` per-surface getters: macro-generated functions accepting `surface_idx`, translating it through `mode_lib->mp.pipe_plane[surface_idx]`, and reading per-plane arrays such as DPPCLK, DLG timings, delivery times, PTE/meta group sizes, swath heights, DET sizes, DCC block properties, MALL values, and PTE row metadata.

The public declarations for these functions live in `display_mode_core.h`. Most getter names are a stable ABI-like surface for DML2 wrapper code and downstream DC code.

## Control Flow

`dml_core_get_row_heights()` relies on previous lines for local declarations and the `CalculateBytePerPixelAndBlockSizes()` call. In this chunk, it selects plane-specific values, emits optional `__DML_RQ_DLG_CALC_DEBUG__` tracing, invokes `CalculateVMAndRowBytes()` with a minimal synthetic configuration, and returns through its two output pointers. The helper intentionally supplies constants such as one DPP, GPUVM enabled, four page-table levels, DCC enabled, zero viewport dimensions, and zero DCC meta pitch because only row-height outputs are needed.

`dml_get_soc_state_bounding_box()` is a bounded array accessor for `states->state_array[state_idx]`. It prints the requested state, asserts if the index is outside `states->num_states`, and returns the selected struct by value.

`cache_ip_soc_cfg()` is the common setup path for both public wrappers. It stores the requested state index, computes `max_state_idx`, copies `mode_lib->soc`, `mode_lib->ip`, and `mode_lib->policy` into `mode_lib->ms`, and snapshots both the requested state and the maximum state with `dml_get_soc_state_bounding_box()`. `cache_display_cfg()` separately copies the caller display configuration into `mode_lib->ms.cache_display_cfg`.

`dml_mode_support()` runs a straight-line wrapper flow: log start, cache IP/SOC/policy and display config, fetch selected-state clocks, call `dml_core_mode_support()`, log the result, and return it.

`dml_mode_programming()` first initializes `clk_cfg` to zero and then sets all clock options to `dml_use_required_freq`. After input caching and clock seeding, the `call_standalone` branch forces `mode_lib->ms.support.ImmediateFlipSupport = 1` and calls `dml_core_mode_support_partial()` before programming. All paths then call `dml_core_mode_programming()` and return the programmed prefetch/immediate-flip support flag.

`mode_support_pwr_states()` validates that the requested state interval is ordered and within the state table, initializes `*lowest_state_idx` to `end_state_idx`, and scans upward. It stops at the first state where `dml_mode_support()` returns true, records that state, and returns a boolean-like `dml_uint_t`.

`dml_mode_support_ex()` is a thin adapter over `mode_support_pwr_states()`. It always uses the last SoC state as the end of the scan. It copies evaluation info only when a supporting state is found; failure leaves `*out_evaluation_info` untouched in this chunk.

The getter block contains no branching except `dml_get_is_phantom_pipe()`. Macro expansion creates many simple functions with direct field reads.

## State And Invariants

- `mode_lib->ms` is the mode-support working state. This chunk repopulates its input snapshots before invoking support or programming: selected/max state indices, selected/max bounding boxes, IP parameters, SoC parameters, policy, and display config.
- `mode_lib->mp` is the mode-programming output state. This chunk does not calculate most `mp` fields directly; it exposes them through getters after `dml_core_mode_programming()` or earlier core calculations have populated them.
- `mode_lib->states.num_states` must be nonzero before `cache_ip_soc_cfg()`, because it computes `max_state_idx = num_states - 1` and fetches the max state without a local empty-table check.
- `state_idx` and `end_state_idx` must be valid indexes into `states.state_array[]`; invalid values assert in `dml_get_soc_state_bounding_box()` or `mode_support_pwr_states()`.
- `dml_mode_programming()` assumes the local `clk_cfg` array loop over `__DML_NUM_PLANES__` matches the size of `dml_clk_cfg_st.dppclk_option[]`.
- Per-surface getters interpret their `surface_idx` argument as an index into `mode_lib->mp.pipe_plane[]`, not directly as a plane index. The returned value comes from the mapped plane.
- `dml_get_is_phantom_pipe()` similarly depends on `mode_lib->mp.pipe_plane[pipe_idx]` being initialized and consistent with `ms.cache_display_cfg.plane.UseMALLForPStateChange[]`.
- Several getters return values from `mode_lib->ms.ip` rather than `mode_lib->ip`, so they reflect the cached IP snapshot used for the most recent calculation, not necessarily later mutations to the top-level `mode_lib->ip`.

## Dependencies

- Internal calculation helpers from earlier in the same file: `CalculateBytePerPixelAndBlockSizes()`, `CalculateVMAndRowBytes()`, `dml_core_mode_support()`, `dml_core_mode_support_partial()`, and `dml_core_mode_programming()`.
- Shared DML structs and enums from `display_mode_core_structs.h`: `display_mode_lib_st`, `dml_display_cfg_st`, `soc_states_st`, `soc_state_bounding_box_st`, `dml_clk_cfg_st`, `dml_mode_support_ex_params_st`, `dml_mode_support_info_st`, and MALL/pstate enums.
- Debug/assert infrastructure: `dml_print()` and `ASSERT()`.
- Header contract in `display_mode_core.h`, which declares these public wrappers and all generated getter symbols.
- Wrapper consumers in nearby DML2 code call this API surface. For example, `dml2_wrapper_fpu.c` prepares and calls `dml_mode_support_ex()` through its packing path, while `dml2_utils.c` consumes getters to populate DLG/RQ timing, DET, MALL, watermark, clock, and bandwidth fields in DC state.

## Risks

- `dml_get_soc_state_bounding_box()` asserts on invalid indexes but still returns `states->state_array[state_idx]` after the assertion block. In builds where `ASSERT()` does not stop execution, an invalid index could still read out of bounds.
- `cache_ip_soc_cfg()` underflows `mode_lib->states.num_states - 1` if `num_states` is zero. This chunk assumes state table initialization happened earlier.
- `dml_mode_support_ex()` only writes `*out_evaluation_info` on success. Callers must clear or ignore the evaluation struct on failure; otherwise stale mode-support diagnostics can survive.
- `dml_mode_programming()` declares a TODO for a clock-configuration input. It currently always uses required clocks and ignores `display_cfg->clk_overrides`, if the caller expected overrides to affect this public wrapper.
- The standalone programming branch unconditionally sets `ImmediateFlipSupport = 1` before partial support calculation. That is an intentional assumption in the comment, but it can mask unsupported immediate-flip cases if a caller uses standalone mode without a prior full support pass.
- Getter functions perform no null, bounds, or freshness checks. They assume a successful prior calculation populated `mode_lib->ms`, `mode_lib->mp`, and `mp.pipe_plane[]`.
- The per-surface getter macro name uses `surface_idx`, but the implementation first indexes `mp.pipe_plane[surface_idx]`. If callers pass a true plane index where a DML pipe index is expected, returned values can be for the wrong plane.
- `display_mode_core.h` declares `dml_get_nonurgent_latency()`, but this chunk's generated scalar getter block does not define it. That declaration/definition mismatch is visible only by comparing with the header and may be resolved elsewhere or be dead API, but no definition appears in this file range.

## Unresolved Cross-Chunk References

- The beginning of `dml_core_get_row_heights()` and its declarations are before this chunk at lines 9939-9979.
- The implementations and detailed state writes for `dml_core_mode_support()`, `dml_core_mode_support_partial()`, and `dml_core_mode_programming()` are earlier in the file. This chunk only wraps and exposes their results.
- The members returned by the getter block are populated across earlier mode-support, prefetch, VM-row, swath/DET, watermark, and programming calculations; this chunk does not show the formulas or validation for those fields.
- Caller-side packing of `dml_mode_support_ex_params_st`, mapping of DC state into `dml_display_cfg_st`, and mapping of DML pipe indexes back into DC pipe contexts are outside this chunk, mainly in DML2 wrapper/util files.
- The declaration mismatch around `dml_get_nonurgent_latency()` needs whole-file or build-level confirmation before determining whether it is an actual link risk or an unused stale declaration.

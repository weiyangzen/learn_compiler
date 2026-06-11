## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.c`
- Purpose: DCN4/FAMS2 PMO implementation for three optimization families: DCC mcache admissibility, UCLK p-state strategy selection, Vmin/ODM tuning, and stutter reserved-vblank tuning.
- Important symbols: static base strategy tables per stream count (`base_strategy_list_*_display`), strategy expansion helpers (`expand_base_strategy`, `expand_variant_strategy`), stage entry points (`pmo_dcn4_fams2_initialize`, `*_init_for_*`, `*_test_for_*`, `*_optimize_for_*`), timing/scheduling evaluators (`build_synchronized_timing_groups`, `is_config_schedulable`, `build_pstate_meta_per_stream`).
- Dependencies: heavily coupled to `dml2_internal_shared_types.h` data layouts, `lib_float_math` helpers, PMO factory wiring, and SoC/IP capability fields such as blackout latencies, pipe counts, FAMS2 timing delays, DRR/SubVP limits.
- Integration role: fills `dml2_pmo_instance` function pointers, precomputes expanded p-state strategy lists into `init_data`, and mutates `display_configuation_with_meta.stage3/4/5` plus PMO scratch during top-level optimization phases.
- Risks: logic is index-sensitive and relies on shared array conventions; the single-stream ODM mcache path indexes `stream_descriptors[i]` while iterating planes, which is suspicious when `num_planes > 1`; scheduling validity is heuristic and complex, so regressions will be hard to localize.
- Study notes: the core mental model is “enumerate candidate per-stream p-state methods, reject by per-method capability/policy/scheduling, then apply the first surviving candidate while optionally increasing latency state.”

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.h`
- Purpose: public internal header for the DCN4/FAMS2 PMO backend.
- Important symbols: exports the stage APIs for initialization, mcache optimization, vmin, p-state support, stutter, and strategy expansion.
- Dependencies: only includes `dml2_internal_shared_types.h`; all ABI is through the shared PMO in/out structs defined there.
- Integration role: consumed by the PMO factory and any top-level code that needs direct access to the DCN4 FAMS2 backend.
- Risks/study notes: very thin header; most behavior is encoded in shared structs, so header stability depends more on `dml2_internal_shared_types.h` than on this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.c`
- Purpose: project-id-based PMO backend selector.
- Important symbols: `dml2_pmo_create`, plus dummy stutter callbacks used for projects that do not implement stage-5 optimization.
- Dependencies: DCN3 PMO backend, DCN4/FAMS2 PMO backend, shared PMO instance struct/function-pointer layout.
- Integration role: central construction point that decides which optimization engine backs `dml2_instance.pmo_instance`.
- Risks: some project IDs receive only partial callback initialization; callers must tolerate null PMO function pointers for unsupported phases.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.h`
- Purpose: factory declaration for creating a PMO instance from a `dml2_project_id`.
- Important symbols: `dml2_pmo_create`.
- Dependencies: shared type headers only.
- Integration role: included by top-level initialization code.
- Risks/study notes: simple interface; backend capabilities are implicit in function-pointer population, not expressed in the type system.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_standalone_libraries/lib_float_math.c`
- Purpose: lightweight standalone math helper library used by DML code paths that avoid libc floating-point helpers.
- Important symbols: min/max/ceil/floor helpers, recursive `math_pow`, approximate `math_log`/`math_log2`, integer `math_log2_approx`, `math_round`.
- Dependencies: only its own header; intentionally self-contained.
- Integration role: used throughout PMO/top code for line-time, latency, and boundary calculations.
- Risks: implementations are approximate and not general-purpose; `math_ceil`/`math_floor` assume positive-ish inputs, `math_log` uses type-punning on `float`, and `ASSERT` is compiled out here.
- Study notes: the file explicitly says it is “HW gospel”; treat it as compatibility logic rather than idiomatic kernel math code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_standalone_libraries/lib_float_math.h`
- Purpose: declarations for the standalone float/integer math helpers.
- Important symbols: the exported `math_*` API surface.
- Dependencies: none.
- Integration role: shared utility header for PMO and top code.
- Risks/study notes: no comments on domain/range guarantees; behavior must be inferred from the C implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_interfaces.c`
- Purpose: public top-interface shims for instance sizing, initialization, mode support, and programming generation.
- Important symbols: `dml2_get_instance_size_bytes`, `dml2_initialize_instance`, `dml2_check_mode_supported`, `dml2_build_mode_programming`, `dml2_build_mcache_programming`.
- Dependencies: `dml2_top_soc15_initialize_instance` for all visible supported projects; instance function-pointer table for later calls.
- Integration role: stable entry layer above project-specific top implementations.
- Risks: only the SOC15 path is wired in the visible code; legacy top initialization exists as a declaration elsewhere but is not selected here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_legacy.c`
- Purpose: placeholder translation unit for legacy top support.
- Important symbols: none visible beyond includes.
- Dependencies: includes core and PMO factories plus legacy structs, suggesting intended bridge code.
- Integration role: likely exists to host `dml2_top_legacy_initialize_instance`, but no implementation is present in the prompt.
- Risks/study notes: header declares a function not shown here; either implementation is omitted from the excerpt or this file is incomplete in the visible subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_legacy.h`
- Purpose: declaration header for legacy top initialization.
- Important symbols: `dml2_top_legacy_initialize_instance`.
- Dependencies: shared internal types.
- Integration role: potential alternate top initializer for non-SOC15 paths.
- Risks/study notes: no visible implementation companion in the provided code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.c`
- Purpose: main SOC15 DML2 orchestration layer: initialize subcomponents, run staged optimization, validate mcache, build programming, and derive mcache register programming.
- Important symbols: optimization-phase helpers (`dml2_top_optimization_*`), mcache algorithms (`dml2_top_mcache_calc_mcache_count_and_offsets`, `dml2_top_mcache_assign_global_mcache_ids`, `dml2_top_mcache_validate_admissability`), top entry points (`dml2_top_soc15_check_mode_supported`, `dml2_top_soc15_build_mode_programming`, `dml2_top_soc15_initialize_instance`).
- Dependencies: factories for MCG/DPMM/core/PMO, shared `display_configuation_with_meta`, core callbacks for `mode_support`/`mode_programming`, PMO stage callbacks, and float math helpers.
- Integration role: this is the execution spine of the DML2.1 pipeline. It sequences stage1 latency state search, stage2 mcache, stage3 p-state, stage4 vmin, stage5 stutter, then maps results into DPM and programming structures.
- Risks: mcache validation is stateful and subtle; `p0pass`/`p1pass` are initialized outside the per-plane loop, so stale success could leak across planes; `calculate_h_split_for_scaling_transform` fills outputs but never reports success for supported transforms; the stutter init wrapper writes through the `uclk_pstate` union arm before calling the stutter arm, which works only because the in/out structs are layout-compatible.
- Study notes: read this file as a generic optimization engine plus SOC15-specific mcache/programming logic. The `optimization_phase` abstraction is the key pattern reused across PMO stages.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.h`
- Purpose: declarations for SOC15 top initialization and exported mcache helpers.
- Important symbols: `dml2_top_soc15_initialize_instance`, `dml2_top_mcache_*`, `dml2_top_soc15_build_mcache_programming`.
- Dependencies: shared internal types.
- Integration role: public internal interface for the SOC15 top backend and mcache programming path.
- Risks/study notes: header exposes helper-level APIs, so other code may depend directly on SOC15 mcache behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_debug.h`
- Purpose: compile-time logging/assert macro layer for DML2.
- Important symbols: `DML_ASSERT`, log levels, `DML_LOG_*`, `DML_ASSERT_MSG`, and array/scalar logging helpers.
- Dependencies: `os_types.h` must provide `ASSERT` and `dm_output_to_console`.
- Integration role: shared tracing surface across core/top/PMO code; logging is stripped by `DML_LOG_LEVEL`.
- Risks: macro-heavy implementation can evaluate arguments multiple times and inject loop variables; logging support is compile-time, so debug visibility depends entirely on build configuration.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_internal_shared_types.h`
- Purpose: central internal ABI header defining shared structs, scratch state, stage metadata, and function-pointer contracts for MCG, DPMM, core, PMO, and top orchestration.
- Important symbols: `display_configuation_with_meta`, stage1-5 state structs, `dml2_pstate_meta`, `dml2_pmo_instance`, `dml2_instance`, all `*_in_out` parameter structs, PMO strategy masks, and top optimization-local scratch types.
- Dependencies: external lib deps, top-level public types, and core shared types.
- Integration role: everything in this subset exchanges data through this header; it is the real contract surface between factories, PMO backends, core, and top orchestration.
- Risks: extremely high coupling, fixed-size arrays everywhere, union-based scratch reuse, and a persistent type-name typo (`display_configuation_with_meta`) that becomes part of the ABI. Any layout change has wide blast radius.
- Study notes: if tracing data flow, start here: `dml2_instance` owns component instances, shared clock tables, PMO options, and per-call scratch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.c`
- Purpose: bridge from DML-computed ODM/MPC requirements to concrete `dc_state.res_ctx.pipe_ctx` topology.
- Important symbols: plane/stream identity helpers (`get_plane_id`, `find_disp_cfg_idx_by_*`), pipe discovery/allocation helpers, ODM/MPC factor extraction (`get_target_*`, `get_source_*`), mapping engines (`map_pipes_for_stream`, `map_pipes_for_plane`, `map_dc_pipes_with_callbacks`, `dml2_map_dc_pipes`).
- Dependencies: DC core types/callbacks, internal wrapper context/types, and architecture-specific differences between DML2.0 legacy arrays and DML2.1 programming outputs.
- Integration role: final resource-management step that translates DML decisions into pipe trees, ODM chains, MPC blend trees, and per-pipe scaling/test-pattern setup.
- Risks: `validate_pipe_assignment` is effectively disabled, so many invariants rely on `ASSERT` only; `free_pipe` zeroes full `pipe_ctx`; mapping logic is full of topology assumptions around duplicated planes, phantom streams, and existing-state reuse.
- Study notes: there are two modes: callback-driven remap for flexible resource management, and a legacy direct pipe-tree builder. Architecture 2.1 reads ODM/DPP counts from generated programming instead of old `disp_cfg->hw` arrays.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.h`
- Purpose: declaration header for DC pipe mapping.
- Important symbols: `dml2_map_dc_pipes`.
- Dependencies: `dml2_dc_types.h` plus forward declarations for wrapper context/mapping/config structs.
- Integration role: consumed by wrapper/resource-management code that needs to materialize DML decisions into DC pipe topology.
- Risks/study notes: single exported function hides a large amount of mutable state and callback dependency.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_types.h`
- Purpose: wrapper include layer for DC-owned types when DML2 is built inside DC.
- Important symbols: none beyond included type providers (`resource.h`, `core_types.h`, `dc_state_priv.h`, etc.).
- Dependencies: DC internal headers.
- Integration role: isolates DML2 code from directly naming DC include sets elsewhere.
- Risks/study notes: this is build-environment glue; portability depends on these DC headers matching the expectations of the wrapper/internal types.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_internal_types.h`
- Purpose: DML2 wrapper-internal context and scratch definitions for the DC-facing layer, including architecture split between legacy v20 and DML2.1 v21.
- Important symbols: `dml2_context`, `dml2_dml_to_dc_pipe_mapping`, `dml2_wrapper_scratch`, `dml21_wrapper_scratch`, `dml2_pipe_combine_scratch`, `enum dml2_architecture`.
- Dependencies: DC types, display mode core headers, wrapper/policy headers, public `dml_top.h`, and DML2.1 wrapper types.
- Integration role: state hub for wrapper/resource-management code; carries mapping tables from DML objects to DC stream/plane IDs and holds both legacy and new-programming working sets.
- Risks: fixed `__DML2_WRAPPER_MAX_STREAMS_PLANES__ == 6` and many parallel validity arrays require disciplined indexing; unionized `v20`/`v21` context makes architecture misuse easy.
- Study notes: when reading `dml2_dc_resource_mgmt.c`, this header explains where mapping tables, architecture mode, callbacks, and v21 programming data come from.

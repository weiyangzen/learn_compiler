## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.h`
- Public DML1/legacy core API: mode support checks, mode programming, bandwidth helpers, row-height calculation, and a large accessor surface over computed results stored in `display_mode_lib_st`.
- Key entry points are `dml_mode_support`, `dml_mode_programming`, `dml_mode_support_ex`, and lower-level `dml_core_*` routines. `dml_get_return_bw_mbps*` exposes SOC-bandwidth calculations independent of full mode programming.
- The accessor macros `dml_get_var_decl` and `dml_get_per_surface_var_decl` generate a stable query API for global/per-surface outputs like watermarks, clocks, swath sizes, DET sizing, TTU timing, and DCC settings.
- Dependency surface is narrow but important: it depends entirely on the data model in `display_mode_core_structs.h`, especially `display_mode_lib_st`, SOC/IP tables, enums, and display config structs.
- Risks: this header is effectively ABI-like because many generated getter names encode internal result fields; duplicated declarations for `dml_get_urgent_latency` appear multiple times, which is harmless in C but signals maintenance drift. `dml_mode_programming(..., bool call_standalone)` mixes `bool` with the DML typedef family, so callers must match kernel/C environment expectations.
- Study note: treat this as the contract layer; the real algorithmic state lives in `mode_support_st`/`mode_program_st` in the structs header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core_structs.h`
- This is the central schema for the legacy DML core: enums for hardware/format/policy space, input config structs, support/programming result structs, scratch structs, and register-image structs.
- Important model objects:
  - `display_mode_lib_st`: top-level context containing project id, policy, IP/SOC capabilities, states, support/programming outputs, and reusable scratch storage.
  - `dml_display_cfg_st`: full input display configuration split into `surface`, `plane`, `timing`, `output`, `writeback`, plus HW/clock overrides.
  - `mode_support_st` and `mode_program_st`: massive result/intermediate containers for feasibility, clocks, bandwidth, prefetch, DET/swath sizing, watermarks, TTU/DLG programming, and power-management support.
- The file is built around fixed-size arrays keyed by `__DML_NUM_PLANES__` and two-state dimensions (`[2]`) for combine/non-combine or state comparisons. That makes it deterministic and allocation-free, but strongly couples algorithms to compile-time maxima.
- Integration role: every other legacy DML file reads or writes these structs; parameter bundles like `CalculatePrefetchSchedule_params_st` and scratch-local structs show the code is organized as pure-ish computational kernels with explicit in/out blocks.
- Risks:
  - ABI/layout sensitivity is high: many structs cross module boundaries and include `bool`-like fields, nested arrays, and typedef’d register structs.
  - Pointer-heavy parameter structs rely on caller lifetime and dimensional correctness.
  - State duplication is large; fields such as clocks, swath sizes, and bandwidths appear in multiple “all states / this state / per state” variants, which increases consistency risk.
- Study note: start from `dml_display_cfg_st`, `dml_mode_eval_policy_st`, `dml_mode_support_info_st`, `mode_support_st`, `mode_program_st`, then use the scratch/params structs as a map of the internal algorithm phases.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_lib_defines.h`
- Defines legacy DML compile-time limits and scalar typedefs: `DCN_DML__NUM_PLANE=8`, `DCN_DML__NUM_PWR_STATE=30`, and aliases like `__DML_NUM_PLANES__`, `__DML_MAX_STATE_ARRAY_SIZE__`.
- Exposes behavioral constants used by algorithms: minimum vstartup, return delay, DCFCLK fudge factor, max prefetch vratio, and permanently enables `__DML_VBA_DEBUG__`.
- Imports platform hooks via `dml_depedencies.h`, `dml_logging.h`, and `dml_assert.h`; those are the only visible external dependencies for math/debug helpers and assertions.
- Integration role: this header fixes the dimensionality and numeric behavior of the whole legacy DML model; nearly every struct and helper depends on it.
- Risks:
  - Debug logging is globally enabled here, so production build behavior depends on downstream `dml_print` handling.
  - The typedef comment highlights VBA/DLL interoperability concerns, but `dml_bool_t` is `bool`, so any external ABI assumptions must match compiler layout exactly.
  - The include name `dml_depedencies.h` is visibly misspelled; if mirrored elsewhere this is fine, otherwise it is brittle.
- Study note: the fixed limits explain the large stack/scratch structs and why arrays are preferred over dynamic containers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.c`
- Utility implementation for legacy DML: math helpers, format/rotation helpers, pipe-plane mapping helpers, and verbose debug printers for config/result/register structs.
- Important symbols:
  - Math: `dml_ceil`, `dml_floor`, `dml_min/max`, `dml_log`, `dml_pow`, `dml_round_to_multiple`.
  - Display helpers: `dml_util_is_420`, `dml_is_vertical_rotation`, `dml_get_cursor_bit_per_pixel`.
  - Topology helpers: `dml_get_num_active_planes`, `dml_get_num_active_pipes`, `dml_get_plane_idx`, `dml_get_pipe_idx`, `dml_calc_pipe_plane_mapping`.
- Dependencies are mostly the legacy DML struct definitions and debug/assert infrastructure from `display_mode_util.h`.
- Integration role: this is shared support code for mode support/programming and for driver-side diagnostics; the print functions expose nearly every config/result struct in human-readable form.
- Risks:
  - `_log(float)` type-puns `float` through `int *`, assuming IEEE-754 layout and violating strict-aliasing rules.
  - `dml_util_is_420` handles only a subset of `enum dml_source_format_class`; unsupported values assert in default, including visible enum members like `dml_444_8`, `dml_420_12`, and monochrome formats.
  - `dml_print_mode_support` appears buggy for USR retraining: it tests `&mode_lib->ms.support.USRRetrainingSupport[j]` instead of the value, making that branch effectively always true when evaluated.
  - `dml_get_num_active_planes` only checks `ViewportWidth > 0`, not height or stream binding.
- Study note: use this file to understand naming conventions and how internal computed fields map to printed diagnostics.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.h`
- Public header for the legacy utility layer, exporting math helpers, debug printers, and plane/pipe mapping helpers.
- It depends on `display_mode_core_structs.h` for all DML types and on `cmntypes.h` plus DML logging/assert headers for kernel-side integration.
- Integration role: this is the reusable helper surface for both calculation code and driver consumers that need to inspect or post-process DML results.
- Risks: function naming and signatures are stable API-like surface area; any change here propagates widely because the helpers expose core structs directly rather than opaque handles.
- Study note: the header groups utilities by purpose cleanly; it is the quickest index into what common operations the legacy DML implementation expects.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.c`
- Translation layer between DC driver state (`dc`, `dc_state`, `dc_stream_state`, `dc_plane_state`, `pipe_ctx`) and DML2.1 input/output structures.
- Main responsibilities:
  - Initialize DML2.1 options and SOC/IP selection: `dml21_populate_dml_init_params`, `dml21_populate_pmo_options`, `dml21_dcn_revision_to_dml2_project_id`.
  - Convert DC stream/plane/timing/output/scaler state into `dml2_display_cfg`: `dml21_map_dc_state_into_dml_display_cfg` plus helper populators.
  - Copy DML results back into DC clock/watermark state: `dml21_copy_clocks_to_dc_state`, `dml21_extract_watermark_sets`, `dml21_set_dc_p_state_type`.
- Dependencies are extensive and driver-facing: DML2 core headers, DC internal types, SOC/IP translator callbacks, scaler-building callbacks, and stream/plane debug flags.
- Integration role: this is the semantic bridge that lets DML2.1 operate as a backend optimizer while DC remains the owner of display topology and resource objects.
- Risks:
  - Several “dummy plane”/“dummy surface” paths synthesize a plane for blanked streams; those defaults cap viewport to 4K and hardcode format/tiling, so they are correctness-sensitive.
  - `map_stream_to_dml21_display_cfg`/`map_plane_to_dml21_display_cfg` use a `-1` sentinel path but return unsigned values; callers store into signed ints, which works by convention but is type-fragile.
  - `populate_dml21_output_config_from_stream_state` leaves `output_dp_link_rate` at `na` and `output_disabled = true` for all cases visible here, with a TODO for validation output. That suggests some fields are intentionally incomplete or populated later.
  - Swizzle conversion deliberately falls back for unsupported modes, especially on N-1 paths; that is practical but can hide capability mismatches.
- Study note: read this file alongside DML2 display config types; most policy/debug knobs entering DML2.1 are injected here rather than in the wrapper itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.h`
- Small public header for the DML2.1 translation bridge, exposing init-param population, DC-state mapping, watermark extraction, HW resource mapping, plane lookup, and min-clock initialization.
- It forward-declares nearly everything, keeping compile dependencies low despite sitting between large DC and DML2 type systems.
- Integration role: consumed by wrapper/util code that needs the conversion routines without pulling in the full implementation.
- Risks: several prototypes reference DML2 types (`dml2_per_plane_programming`, `dml2_pipe_configuration_descriptor`, `dml2_per_stream_programming`) without visible forward declarations in this header, so correctness depends on include order in users.
- Study note: this header marks the boundary between “translation” concerns and higher-level wrapper orchestration.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.c`
- Support utilities for DML2.1 wrapper execution: mapping between DML and DC identifiers, pipe lookup, DC pipe programming, phantom stream/plane management, MALL accounting, and FAMS2 programming extraction.
- Important symbols:
  - Mapping/lookup: `dml21_helper_find_dml_pipe_idx_by_stream_id`, `dml21_find_dml_pipe_idx_by_plane_id`, `dml21_get_plane_id`, `find_valid_pipe_idx_for_stream_index`, `find_pipe_regs_idx`.
  - Pipe programming: `dml21_find_dc_pipes_for_plane`, `dml21_program_dc_pipe`, `dml21_pipe_populate_global_sync`.
  - Phantom handling: `dml21_handle_phantom_streams_planes`, plus local `dml21_add_phantom_stream/plane`.
  - FAMS2 and plane-format helpers: `dml21_build_fams2_programming`, `dml21_is_plane1_enabled`.
- Dependencies are callback-heavy: most work is delegated through `dml_ctx->config.callbacks` and `svp_pstate.callbacks`, so this file glues DML programming to live DC objects rather than computing policy itself.
- Integration role: after DML2.1 produces programming, this file is what materializes it into `pipe_ctx`, `bw_ctx`, phantom topology, and DMUB FAMS2 payloads.
- Risks:
  - Plane IDs are packed as `(stream_index << 16) | plane_index`; that is simple but bakes in width assumptions.
  - `dml21_is_plane1_enabled` infers two-plane formats via enum range comparison, which is compact but brittle if enum ordering changes.
  - Phantom plane creation copies many fields from main planes/streams and mutates a subset; any newly added DC fields are easy to forget here.
  - `dml21_map_hw_resources` marks all mapping entries valid unconditionally, even when source mapping slots may be unset.
- Study note: follow `dml21_program_dc_pipe` to see exactly which DML outputs become HUBP regs, DET sizing, unbounded request state, p-state mode, and MALL size accounting.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.h`
- Header for the DML2.1 utility/orchestration helpers: lookup, pipe programming, phantom handling, FAMS2 building, and format helpers.
- It forward-declares DC/DML types to avoid broad include coupling and is used by both non-FPU and FPU wrapper code.
- Integration role: shared operational surface for wrapper logic that must convert DML programming into live DC resource programming.
- Risks: like the translation header, some prototypes rely on include-order availability of DML2 types not declared locally.
- Study note: function grouping here reflects the DML2.1 post-processing pipeline: identify pipes, program them, then handle phantoms/FAMS2.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.c`
- Non-FPU wrapper lifecycle code for DML2.1 context creation, destruction, and deep-copying.
- Core behavior:
  - `dml21_allocate_memory` allocates `dml2_context`, embedded `dml2_instance`, and `dml2_display_cfg_programming`, then wires internal pointers.
  - `dml21_create` allocates and calls `dml21_init`.
  - `dml21_copy` preserves destination-owned allocations, memcpy-copies the context and internal blobs, restores pointers, then reinitializes the copied DML instance to repair internal references.
- Dependencies are the DML2.1 wrapper FPU init path plus kernel allocation APIs wrapped by `DC_RUN_WITH_PREEMPTION_ENABLED`.
- Integration role: this is the ownership layer around the heavier FPU-mode validation/programming implementation.
- Risks:
  - Allocation failure paths do not unwind earlier successful allocations, so partial-create leaks are visible.
  - `dml21_destroy` frees inner allocations but not the outer `dml2_context`; caller ownership must be exact.
  - Copy correctness depends on `dml2_initialize_instance` fully rebuilding all internal self-references after raw `memcpy`.
- Study note: this file shows that `dml2_context` is not trivially copyable despite being copied with `memcpy`; the explicit pointer repair is essential.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.h`
- Public wrapper API for DML2.1 context lifecycle plus two exposed data containers: external SOC/IP overrides and per-plane MALL/mcache allocation description.
- Important exported structs:
  - `socbb_ip_params_external`: tooling/debug path for injecting external SOC bounding-box and IP capability data.
  - `dc_mcache_params`: driver-facing mcache allocation summary including validity, dedicated-MALL requirements, sharing rules, and x-offset partition tables.
- Integration role: this header is the top-level DC-facing entry point for creating/copying a DML2.1 context and interpreting certain programming outputs.
- Risks: `dc_mcache_params` layout is effectively driver ABI within the display stack; the slice-offset semantics are subtle and must stay synchronized with whatever programs HUBP mcache registers.
- Study note: the long comment on `mcache_x_offsets_plane*` is valuable; it explains the slice/wrap model better than the implementation files do.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.c`
- FPU-required execution path for DML2.1: initialization/reinit, validation, full mode programming, DC-state programming extraction, and mcache programming generation.
- Main control flow:
  - `dml21_init` stores config, injects DC debug-forced pstate options, populates DML init params, then calls `dml2_initialize_instance`.
  - `dml21_validate` dispatches either support-only (`dml21_check_mode_support`) or full programming (`dml21_mode_check_and_programming`).
  - Full programming maps DC state into DML config, builds programming, optionally maps HW resources/phatoms, allocates mcache, copies clocks/watermarks, and builds FAMS2 payloads.
- Dependencies are broad: DML top-level APIs, translation helpers, utils, DC resource mapping, FPU wrapper types, and DC callback suites.
- Integration role: this is the actual execution engine that turns a `dc_state` into DML feasibility plus concrete programming artifacts.
- Risks:
  - In `dml21_calculate_rq_and_dlg_params`, `max_supported_dispclk_khz` and `max_supported_dppclk_khz` index `clk_values_khz[num_clk_values]` when `num_clk_values > 1`; with normal count semantics that is an off-by-one read.
  - The code repeatedly scrubs and re-adds phantom streams/planes around validation/programming, so ordering with external state management is sensitive.
  - `dml21_prepare_mcache_programming` uses plane indices from prior mapping state; stale mapping or phantom count drift would misaddress per-plane programming arrays.
- Study note: this file is the best map of the end-to-end DML2.1 workflow in DC: config import, mode check, programming build, resource mapping, clock/watermark export.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.h`
- Public FPU-path API for DML2.1 init/reinit, validation, and mcache programming preparation.
- The comments clarify the split between support-only validation and full programming, and explicitly call out concurrency limits for `dml21_validate`.
- Integration role: DC code needing actual DML execution, not just allocation, includes this header.
- Risks: the concurrency note matters because the implementation mutates shared `dml2_context` scratch/programming state; callers must not treat validation as reentrant on the same context.
- Study note: this header is the concise contract for the whole DML2.1 runtime path.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn42_soc_bb.h`
- Static SOC/IP capability definition for DCN4.2, plus a reusable QoS preset and a DDR5 power-management variant.
- Key content:
  - `dml2_socbb_dcn42`: clock table, QoS derates, PM blackout/stutter timings, vmin limit, VM page sizes, bus widths, mcache geometry, and max FCLK-for-UCLK-DPM.
  - `dml2_dcn42_max_ip_caps`: pipe/OTG/DSC counts, buffer sizes, max flip timing, SubVP/FAMS2 timing constants.
  - `dml_dcn42_variant_a_soc_qos_params`: standalone QoS preset duplicating much of the SOC BB QoS block.
- Integration role: feeds DML2.1 instance initialization for DCN42 when native SOC bounding-box construction or static tables are used.
- Risks:
  - `dcn42_ddr5_power_management_parameters` is a non-`static`, non-`const` definition in a header, which can create multiple-definition link failures if included by more than one translation unit.
  - QoS data is duplicated in both `dml_dcn42_variant_a_soc_qos_params` and `dml2_socbb_dcn42.qos_parameters`, creating drift risk.
- Study note: compare this with `dcn4_soc_bb.h`; DCN42 uses `dml2_qos_param_type_dcn3`, not `dcn4x`, despite being a newer project.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn4_soc_bb.h`
- Static SOC/IP capability definition for DCN4.01, with a richer multi-state clock/QoS model than the DCN42 table.
- Key content:
  - `dml2_socbb_dcn401`: multi-entry clock tables for UCLK/FCLK/DCFCLK/etc., DCN4x QoS parameters, large DRAM blackout/stutter timings, MALL size, VM settings, and mcache geometry.
  - `dml2_dcn401_max_ip_caps`: pipe/OTG/DSC counts, buffers, flip timing, SubVP/FAMS2 timing budgets.
  - `dml_dcn4_variant_a_soc_qos_params`: reusable DCN4x QoS preset including per-UCLK-DPM latency tables.
- Integration role: baseline SOC/IP input for DML2.1 on DCN4.01.
- Risks:
  - Like the DCN42 file, QoS content is duplicated between the standalone preset and the embedded SOC BB, which is easy to desynchronize.
  - The per-UCLK-DPM table is dense and state-indexed; any consumer assuming fewer/more states must align with DML2 core expectations exactly.
- Study note: this file is the clearest source for how DCN4x models urgent/non-urgent memory latency across UCLK states.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml2_external_lib_deps.h`
- Minimal external dependency shim for DML2, currently only including `os_types.h`.
- Integration role: gives DML2 headers a single place to pick up platform/basic type dependencies from the DC/kernel environment.
- Risks: intentionally tiny, so any future external dependency growth likely shows up here first and propagates widely.
- Study note: useful marker that DML2 tries to keep its platform surface narrow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top.h`
- Top-level public DML2 API declaration header.
- Exposes the four core operations:
  - `dml2_get_instance_size_bytes`
  - `dml2_initialize_instance`
  - `dml2_check_mode_supported`
  - `dml2_build_mode_programming`
  - `dml2_build_mcache_programming`
- Dependency is just `dml_top_types.h`, making this the clean public façade over the much larger internal type graph.
- Integration role: every wrapper layer ultimately funnels through these entry points; this is the most stable DML2 contract visible in the subset.
- Risks: all APIs use in/out aggregate structs, so semantic versioning depends on struct layout compatibility in `dml_top_types.h`.
- Study note: the comments define the intended separation between feasibility, full programming, and post-programming mcache generation.

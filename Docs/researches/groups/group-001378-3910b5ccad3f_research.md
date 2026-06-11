## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/dce_calcs.c`
- Purpose: implements the legacy AMD display bandwidth model for DCE hardware. It converts `pipe_ctx` display state plus ASIC/VBIOS capability tables into required `yclk`/`sclk`/`dispclk`, p-state/stutter decisions, and watermark values consumed by `dce_bw_output`.
- Important symbols: `bw_calcs_version_from_asic_id()` maps `hw_asic_id` families/revisions to `enum bw_calcs_version`; `bw_calcs_init()` seeds `bw_calcs_dceip` and `bw_calcs_vbios` tables with per-ASIC constants; `populate_initial_data()` translates live pipes into `bw_calcs_data`; `calculate_bandwidth()` is the core solver; `bw_calcs()` orchestrates repeated solves and copies watermarks/clocks into `calcs_output`; `is_display_configuration_supported()` does final max-clock gating.
- Dependencies: AMD DC core types and helpers from `resource.h`, `dc.h`, `core_types.h`, `dal_asic_id.h`, `dce_calcs.h`, `calcs_logger.h`, `dm_services.h`; heavy use of `bw_fixed` arithmetic helpers (`bw_mul`, `bw_div`, `bw_ceil2`, `bw_floor2`, comparisons), kernel allocation wrappers (`kzalloc_obj`, `kzalloc_objs`, `kfree`), and DC topology helpers such as `resource_is_pipe_type()` / `resource_are_streams_timing_synchronizable()`.
- Integration role: this file is the bridge between abstract display pipe state and hardware programming limits. The output fields populated here are directly shaped for watermark programming (`urgent_wm_ns`, `stutter_*`, `nbp_state_change_*`) and clock requests (`dispclk_khz`, `sclk_khz`, `yclk_khz`).
- Configuration/model notes: per-ASIC cases in `bw_calcs_init()` encode the real hardware envelope: memory type, channel width/count, clock levels, line-buffer sizes, compression support, scatter-gather capability, writeback support, and prefetch/tiling behavior. `bw_calcs()` intentionally reruns the model under modified VBIOS clock tables to derive watermark sets `a/b/c/d`.
- Risks: `calculate_bandwidth()` is monolithic and mutates a very wide scratch struct, so auditing correctness is difficult; `bw_calcs()` casts away `const` on `vbios` and temporarily rewrites clock levels before restoring them; several paths encode fixed assumptions such as writeback being tied to display pipe 1 and surface-slot numbering being hard-coded.
- Suspicious points worth checking: the code comments say “clamp maximum chunk limit” but use `bw_max2(127, current)`; the FBC condition references `bw_def_blended` while nearby code uses `bw_def_blend`; `mcifwr_all_surfaces_burst_time` is explicitly tagged `/* todo: this is a bug*/` in multiple ASIC initializers.
- Study notes: when tracing behavior, follow the pipeline in this order: `populate_initial_data()` surface setup, mode-support checks, request/buffer sizing, clock/p-state feasibility, then watermark export. The surface index contract documented near the top is essential for understanding later array writes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/fixpt31_32.c`
- Purpose: provides 31.32 fixed-point math primitives used by display calculations and hardware register packing.
- Important symbols: `dc_fixpt_from_fraction()`, `dc_fixpt_mul()`, `dc_fixpt_sqr()`, `dc_fixpt_recip()`, trigonometric/exponential/log helpers (`dc_fixpt_sinc`, `dc_fixpt_sin`, `dc_fixpt_cos`, `dc_fixpt_exp`, `dc_fixpt_log`), and format conversion helpers such as `dc_fixpt_u4d19()`, `dc_fixpt_clamp_u0d14()`, `dc_fixpt_from_ux_dy()`.
- Dependencies: `include/fixed31_32.h` for the fixed-point type, constants, and helper APIs; `dm_services.h` for `ASSERT`; kernel 64-bit division helpers `div64_u64_rem()` and `div64_s64()`.
- Integration role: this is numeric infrastructure for the DC subsystem. The `ux_dy`/`clamp_ux_dy` family explicitly targets hardware programming formats like scaler coefficients and register fields, while the transcendental helpers support geometry/scaling math elsewhere.
- Implementation notes: arithmetic is done by splitting integer/fractional halves with `GET_INTEGER_PART` and `GET_FRACTIONAL_PART`; multiplication rounds the low product using `dc_fixpt_half`; `exp()` reduces via `ln(2)` and shifts; `log()` uses iterative refinement based on `exp()`.
- Risks: many error cases rely on `ASSERT` rather than runtime handling, including positive-only assumptions for `log()` and implicit nonzero denominator/divisor requirements; `dc_fixpt_cos()` explicitly lacks argument normalization; the Taylor/Newton implementations carry TODOs and are approximation-oriented rather than numerically hardened.
- Study notes: the most ABI-relevant part is the integer-format packing/unpacking at the end of the file. If researching register programming, start with `ux_dy()` and the `dc_fixpt_u*d*` wrappers before the transcendental code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/logger.h`
- Purpose: placeholder header for a DAL/DC logger interface.
- Important symbols/configuration: only the include guard `__DAL_LOGGER_H__`; there are no declarations, macros, or types.
- Dependencies: none visible beyond standard preprocessing.
- Integration role: currently acts as a no-op include target. Its presence suggests other files may include a stable logger header path even when no logger API is needed here.
- Risks: because it is empty, any expected logger contract must come from elsewhere; the file can mask missing includes during refactors because inclusion succeeds without providing symbols.
- Study notes: there is nothing ABI- or build-relevant here beyond the guard itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/vector.c`
- Purpose: generic heap-backed vector implementation for DAL/DC code, handling construction, append/insert, removal, cloning, reserve, and destruction.
- Important symbols: `dal_vector_construct()`, `dal_vector_presized_create()`, `dal_vector_create()`, `dal_vector_destroy()`, `dal_vector_at_index()`, `dal_vector_insert_at()`, `dal_vector_append()`, `dal_vector_clone()`, `dal_vector_reserve()`, `dal_vector_clear()`.
- Dependencies: `include/vector.h` for `struct vector`; `dm_services.h` for `BREAK_TO_DEBUGGER`; kernel allocators `kcalloc`, `krealloc`, `kfree`; `memmove`; `struct dc_context` is stored on the vector for cloning/recreation.
- Integration role: reusable container utility for subsystems that need dynamically sized arrays without depending on STL-like facilities. It preserves element size metadata and exposes raw element storage by index.
- Implementation notes: the container stores untyped bytes plus `struct_size`; insertion grows capacity by doubling via `calc_increased_capacity()`; the presized constructor optionally fills all elements from one initial value blob.
- Risks: pointer arithmetic is performed on `void *`/untyped container storage, which depends on GNU C behavior; `dal_vector_insert_at()` does not validate `position <= count`, so invalid positions can create out-of-bounds moves/writes; growth logic has no explicit overflow protection on `capacity * struct_size`.
- Study notes: cloning preserves raw bytes only, not deep ownership. This is a byte-container abstraction, so callers are responsible for lifetime rules of pointed-to members inside stored structs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/Makefile`
- Purpose: registers the DC BIOS parser/command-table objects with the AMD display build.
- Important symbols/configuration: `BIOS` lists common parser objects; `AMD_DAL_BIOS = $(addprefix $(AMDDALPATH)/dc/bios/,$(BIOS))`; `AMD_DISPLAY_FILES += $(AMD_DAL_BIOS)` injects them into the broader driver build; `CONFIG_DRM_AMD_DC_SI` gates the DCE6 helper object.
- Dependencies: relies on higher-level Kbuild variables `AMDDALPATH` and `AMD_DISPLAY_FILES`, plus subdirectory object files under `dc/bios/`, `dc/bios/dce60/`, `dce80/`, `dce110/`, and `dce112/`.
- Integration role: this file is the linkage point that decides which BIOS parsing backends are compiled into the display component. It also encodes generation-specific helper selection policy.
- Configuration notes: DCE8, DCE110, and DCE112 helpers are always appended here; DCE6 support is conditional and explicitly documented as required for any DCE6.x build.
- Risks: object lists are fully manual, so new parser/helper files must be added here explicitly; comments describe derivation rules, but enforcement is by convention rather than generated dependency logic.
- Study notes: for build-surface research, this file shows that BIOS parsing support is split between common parser code and per-generation command-table helpers.

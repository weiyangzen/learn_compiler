## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.c`
- Purpose: main adapter between external pipe/SOC/IP inputs and the DML “VBA” working state. It caches inputs, materializes `mode_lib->vba.*` arrays, triggers `mode_lib->funcs.recalculate()` / `validate()`, and exposes many getter APIs for calculated clocks, watermarks, bandwidth, and per-pipe timing values.
- Important symbols: `dml_get_voltage_level()` is the main entry that compares cached `soc`, `ip`, and `pipes`, optionally recalculates, validates, and returns `vba.VoltageLevel`. `fetch_socbb_params()`, `fetch_ip_params()`, and `fetch_pipe_params()` copy normalized inputs into the huge `vba` state. The `dml_get_attr_func` / `dml_get_pipe_attr_func` macros generate most public getters. Utility routines include `ModeSupportAndSystemConfiguration()`, `Calculate256BBlockSizes()`, `CalculateMinAndMaxPrefetchMode()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, and `CalculateWriteBackDISPCLK()`.
- Dependencies: relies heavily on `struct display_mode_lib` layout from `display_mode_lib.h`, especially `soc`, `ip`, `vba`, `funcs`, and cached `display_e2e_pipe_params_st` data. Math helpers come from `dml_inline_defs.h`; logging/assertions come from the DML/logger environment.
- Integration role: this is the public-facing query layer for higher display code. Other code can ask for “current urgent watermark”, “per-pipe DPPCLK”, “surface size in MALL”, etc. without understanding internal spreadsheet-style state.
- Risks: cache invalidation uses `memcmp()` on struct payloads, so padding or partially initialized pipe structs can force false recalculations or hide semantic changes. `fetch_pipe_params()` contains many hardcoded policy defaults and `TODO` comments, so callers must understand some fields are approximated. There is also an unusual `for (i = 0; i <= mode_lib->vba.soc.num_states; i++)` population loop that is layout-sensitive and worth checking against array bounds/constants.
- Study notes: the pipe-to-plane collapsing logic is important. Horizontal split pipes are merged into one plane via `pipe_plane[]`/`DPPPerPlane[]`, overlays are grouped via `BlendingAndTiming[]`, and VM/MALL/immediate-flip flags are derived here before deeper DML math runs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.h`
- Purpose: public declarations for the VBA layer plus the full `struct vba_vars_st`, which is the central mutable state block for DML mode-support, watermark, and bandwidth calculations.
- Important symbols: the `dml_get_attr_decl` and `dml_get_pipe_attr_decl` macros declare the getter surface exported by `display_mode_vba.c`. `ModeSupportAndSystemConfiguration()`, `CalculateMinAndMaxPrefetchMode()`, and `CalculateWriteBackDISPCLK()` are the other main APIs. `vba_vars_st` contains copied inputs (`ip`, `soc`), per-plane/per-state arrays, intermediate scratch values, final outputs, and caches like `cache_pipes[]` and `pipe_plane[]`.
- Dependencies: depends on many DML types and constants defined elsewhere such as `ip_params_st`, `soc_bounding_box_st`, `display_e2e_pipe_params_st`, `DmlPipe`, `Watermarks`, `DC__NUM_DPP__MAX`, and `DC__VOLTAGE_STATES`.
- Integration role: acts as the ABI between multiple DML calculation phases. Most other DML code reads or writes fields on this struct instead of passing explicit argument bundles.
- Risks: this struct is extremely large, mutation-heavy, and contains many similarly named fields (`DCCEnable` vs `DSCEnable`, `OutputBPP` vs `OutputBpp`, cached vs per-state vs “this state”), which makes misuse easy. The presence of many `dummy_*` fields and “Missing from VBA” comments shows it is preserving spreadsheet/HW-model shape, so layout and naming stability matter more than cleanliness.
- Study notes: understanding the field naming convention helps. Arrays indexed by `DC__NUM_DPP__MAX` are usually per active plane/pipe; `[DC__VOLTAGE_STATES][2]` patterns represent per-voltage and prefetch-mode variants; “Final”, “ThisState”, and “PerState” suffixes usually indicate progressively later calculation stages.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.c`
- Purpose: debug-only pretty printers for requestor-queue, deadline-generator, and TTU parameter/register structs.
- Important symbols: `print__rq_params_st()`, `print__rq_regs_st()`, `print__dlg_regs_st()`, and `print__ttu_regs_st()` are the top-level dump helpers; the `print__data_*` routines handle luma/chroma sub-structs.
- Dependencies: includes `display_rq_dlg_helpers.h` for struct declarations and `dml_logger.h` for `dml_print()`.
- Integration role: used by the RQ/DLG calculators to emit a readable trace of derived values and register encodings.
- Risks: there is no null checking or log throttling. In verbose builds these functions can dump large amounts of state.
- Study notes: these functions are useful for reverse-mapping register fields to conceptual inputs because they preserve the naming used by the calculation code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.h`
- Purpose: header for the debug print helpers used by DML RQ/DLG code.
- Important symbols: declarations for `print__rq_params_st()`, `print__dlg_sys_params_st()`, `print__rq_regs_st()`, `print__dlg_regs_st()`, and `print__ttu_regs_st()`.
- Dependencies: includes `display_mode_lib.h` so all `_vcs_dpi_display_*` struct types are visible.
- Integration role: lightweight debug interface shared by calculator code.
- Risks: minimal by itself; its usefulness depends on the underlying logger macros being enabled.
- Study notes: there is no conditional compilation here, so any gating of debug output happens deeper in the logging path.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.c`
- Purpose: DCN1-era implementation for deriving request-queue sizing, detile-buffer split, DLG register values, and TTU/QoS parameters from a source pipe description and system timing/watermark inputs.
- Important symbols: `dml1_extract_rq_regs()` converts register-agnostic sizing into encoded register fields. `dml1_rq_dlg_get_rq_params()` builds `rq_param` from source format/tiling/pitch/viewport data. `dml1_rq_dlg_get_dlg_params()` computes active/prefetch/vblank/flip timing registers. Internals like `get_surf_rq_param()`, `handle_det_buf_split()`, `dml1_rq_dlg_get_row_heights()`, `get_refcyc_per_delivery()`, `get_swath_need()`, and `get_vratio_pre()` hold the core math.
- Dependencies: consumes `mode_lib->soc` and `mode_lib->ip` capabilities, source/destination pipe structs, DML math helpers from `dml_inline_defs.h`, and debug printers from `display_rq_dlg_helpers.h`. It also depends on enum values like `dm_sw_linear`, `dm_vert`, `dm_420_10`, and cursor formats.
- Integration role: bridges the generic DML model to hardware-programmable RQ/DLG/TTU registers. It is the main place where viewport geometry, tiling, VM/DCC usage, interlace, and split-pipe behavior become exact register numbers.
- Risks: many fixed constants are baked in (`8192` chunk bytes, `2048` meta group, `24` DCFCLK cycles for prefetch XY calc, QoS defaults), so portability across generations is intentionally limited. Several comments call out workarounds and assumptions, including the `DEGVIDCN10-137` bug workaround and incomplete 4:2:2 / 4:2:0 handling. The code relies on `ASSERT()` for invalid states instead of returning structured errors.
- Study notes: row-height logic appears twice: once inline in `get_surf_rq_param()` and once as `dml1_rq_dlg_get_row_heights()`, with a consistency assertion between them. That duplication is a maintenance hotspot. Also note how interlace halves some vertical timing quantities and how hsplit pipes use `full_recout_width` when available.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.h`
- Purpose: public API for the DCN1 request-queue/deadline/TTU calculator.
- Important symbols: `dml1_extract_rq_regs()`, `dml1_rq_dlg_get_rq_params()`, and `dml1_rq_dlg_get_dlg_params()`.
- Dependencies: forward-declares `struct display_mode_lib` and includes `display_rq_dlg_helpers.h` so all relevant parameter/register structs are in scope.
- Integration role: entry point for callers that need either abstract RQ params or final register programming values.
- Risks: minimal header-level risk; callers must supply internally consistent pipe/system structs or the implementation will assert.
- Study notes: the comments are useful because they distinguish register-agnostic RQ parameter derivation from the later register-encoding step.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_inline_defs.h`
- Purpose: common inline math and utility layer used throughout DML code, wrapping lower-level `dcn_bw_*` helpers with DML naming.
- Important symbols: `dml_min/max` families, `dml_ceil/floor/round`, `dml_pow`, `dml_fmod`, `dml_round_to_multiple()`, `dml_abs()`, and `dml_log2()`.
- Dependencies: includes `dcn_calc_math.h` for actual numeric operations and `dml_logger.h` for consistent inclusion in DML translation units.
- Integration role: keeps the spreadsheet-derived DML code readable by using short, domain-specific helper names instead of direct kernel math helpers.
- Risks: `dml_log2(double)` is not a true logarithm; it inspects the IEEE-754 exponent bits and is only correct for the power-of-two-style values this code expects. It is representation- and aliasing-sensitive. The zero-granularity guards in `dml_ceil/floor` return `0`, which can hide caller bugs.
- Study notes: many DML formulas assume powers of two and exact binary encodings, so this header is part of the implementation contract, not just convenience code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_logger.h`
- Purpose: tiny macro bridge from DML code to the AMD display logging backend.
- Important symbols: `dml_print(...)` and `DTRACE(...)` both expand to `DC_LOG_DML(...)`; `DC_LOGGER` aliases `mode_lib->logger`.
- Dependencies: assumes the build environment provides `DC_LOG_DML` and that many call sites have a `mode_lib` variable in scope.
- Integration role: unifies normal prints and trace prints under the same logging primitive, which is why the calculator/debug code can emit extensive diagnostics without knowing the backend.
- Risks: purely macro-based, so scope assumptions are implicit and misuse is caught only at compile time.
- Study notes: there is no distinction between trace and non-trace at this layer; both names currently map to the same logger call.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/qp_tables.h`
- Purpose: static data tables for DSC rate-control quantization parameters, indexed by chroma mode, bits-per-component, min/max flavor, and target bits-per-pixel.
- Important symbols: many `static const qp_table qp_table_<mode>_<bpc>bpc_<min|max>` objects, each containing `qp_entry` rows with `.bpp` and a 15-element QP set.
- Dependencies: relies on `qp_table`, `qp_entry`, and `qp_set` typedefs from `rc_calc_fpu.h`; there is no local include guard or local type definition.
- Integration role: read-only lookup backend for `get_qp_set()` in `rc_calc_fpu.c`.
- Risks: because this is a header full of `static const` definitions and no guard, every including translation unit gets its own copy, and include-order/type visibility must already be correct. Table indexing also assumes the caller uses the exact bpp step encoded here, typically 0.5 increments.
- Study notes: each row maps one target bpp to 15 QP thresholds. The data is split into “min” and “max” sets, which are later combined with offset tables to produce full DSC RC configuration.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.c`
- Purpose: computes DSC rate-control parameters in floating-point context, using QP lookup tables plus formula-derived offsets and thresholds.
- Important symbols: `_do_calc_rc_params()` is the exported calculator. `get_qp_set()` selects a QP table row via `table_hash`, `MODE_SELECT`, and `TABLE_CASE`. `get_ofs_set()` generates the 15-entry offset set. Local helpers `median3()` and `dsc_roundf()` support policy formulas.
- Dependencies: includes `rc_calc_fpu.h`, `qp_tables.h`, and `amdgpu_dm/dc_fpu.h`; it explicitly calls `dc_assert_fp_enabled()`. It also expects helpers/macros like `swap`, `min`, `memcpy`, and `dm_error` from the surrounding kernel include environment.
- Integration role: fills `struct rc_params` for DSC encoder setup from colour mode, BPC, DRM bpp, native-422/420 mode flag, slice geometry, and DSC minor version.
- Risks: the API parameter `is_navite_422_or_420` is misspelled and easy to copy into other code. `get_qp_set()` silently returns if no table matches and only logs an error if the computed row index exceeds the table size. The index formula assumes table rows are spaced by 0.5 bpp and that incoming bpp aligns with the first row.
- Study notes: minor-version handling matters. For DSC 1.1-style `CM_444`, the code decrements quantization limits and both QP arrays by one. Native 4:2:2 / 4:2:0 modes also reinterpret bpp by dividing the input target in half before lookup.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.h`
- Purpose: public interface and data layout for DSC rate-control calculation.
- Important symbols: `struct rc_params` is the full result payload, including QP min/max arrays, offsets, quantization limits, fullness/xmit settings, and RC thresholds. Enums `colour_mode`, `bits_per_comp`, and `max_min` define the selector space. `QP_SET_SIZE`, `qp_set`, `qp_entry`, and `qp_table` support the lookup-table layer. `_do_calc_rc_params()` is the exported function.
- Dependencies: includes `os_types.h` and `<drm/display/drm_dsc.h>` for kernel and DSC types.
- Integration role: this header is the contract between DSC users and the implementation/data files (`rc_calc_fpu.c` and `qp_tables.h`).
- Risks: raw integer fields expose hardware-tuned values without extra validation or units. The `qp_table` typedef is consumed by a separate data header, so include discipline matters.
- Study notes: `qp_table` is a typedef for an array of `struct qp_entry`, which is why the data header can define `static const qp_table ...` tables directly.

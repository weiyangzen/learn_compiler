## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.c`
- Purpose: DCN3.0 request-queue, display-logic-generator, and TTU calculator. It converts per-pipe source/scaler/timing/clock inputs into `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st`.
- Important symbols: `is_dual_plane()` classifies formats needing luma/chroma handling; `get_refcyc_per_delivery()` is the core refclk pacing formula reused for line/request/cursor delivery; `get_meta_and_pte_attr()` derives swath, meta, dPTE, and group geometry; `handle_det_buf_split()` decides 256B vs 128B request behavior and detile buffer split; `dml30_rq_dlg_get_rq_reg()` and `dml30_rq_dlg_get_dlg_reg()` are the public entry points.
- Dependencies: relies heavily on DML math/helpers from `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, `display_mode_vba_30.h`, plus many external calculators such as `get_tcalc`, `get_min_ttu_vblank`, `get_dst_y_prefetch`, `get_wm_*`, `get_dsc_delay`, and pretty-printers like `print__rq_regs_st`.
- Integration role: this is the bridge from abstract DML timing/bandwidth state to hardware-programmable register fields. It consumes `display_pipe_params_st` / `display_e2e_pipe_params_st` and the current `mode_lib` IP/SOC tables, so SoC-specific bounding boxes directly shape its results.
- Risks: dense fixed-point/log2 arithmetic assumes nonzero valid dimensions; many register range checks are `ASSERT`s only. There are explicit hacks/TODOs: 4:2:0 DCC paths reuse luma values, dynamic metadata VM handling is called a hack, ODM logic depends on `full_recout_width`, and several hard-coded expansion/QoS values are not parameterized. Global correctness is sensitive to input consistency such as pitch, viewport, page size, and det buffer size.
- Study notes: the flow is `get_surf_rq_param` -> `dml_rq_dlg_get_rq_params` -> `extract_rq_regs` for RQ, and `dml_rq_dlg_get_dlg_params` for DLG/TTU. For reverse-engineering, track swath width/height, `req_per_swath_ub`, `dpte_groups_per_row_ub`, and `meta_chunks_per_row_ub`; those fan out into most register fields.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.h`
- Purpose: public interface for the DCN3.0 RQ/DLG calculator implementation.
- Important symbols: `dml30_rq_dlg_get_rq_reg()` returns request-queue register fields from one `display_pipe_params_st`; `dml30_rq_dlg_get_dlg_reg()` returns DLG/TTU register fields for one pipe within an end-to-end pipe array and exposes policy toggles such as `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`.
- Dependencies: includes `display_rq_dlg_helpers.h` for the register/parameter struct types and forward-declares `struct display_mode_lib`.
- Integration role: this header is the stable call surface used by higher-level DCN code after DML has populated clocks, timing, and bandwidth state.
- Risks: API is thin and makes correctness depend on caller-provided struct initialization and coherent `mode_lib` contents; there is no validation contract described here beyond comments.
- Study notes: comments clarify that the functions are intended to populate already-defined register structs, not to own DML state setup.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.c`
- Purpose: DCN3.01 FPU-side bandwidth model setup. It defines DCN3.01 IP/SOC bounding boxes, watermark tables, updates DML bounding data from SMU/clock tables, and computes watermarks plus DLG inputs.
- Important symbols: global `dcn3_01_ip` and `dcn3_01_soc` are the baseline DML configuration tables; `ddr4_wm_table` and `lpddr5_wm_table` provide canned watermark latencies; `calculate_wm_set_for_vlevel()` temporarily patches SOC latency fields and queries DML `get_wm_*`; `dcn301_fpu_update_bw_bounding_box()` maps runtime clock tables into `dcn3_01_soc`; `dcn301_fpu_calculate_wm_and_dlg()` fills watermark sets A-D, updates per-pipe dispclk/dppclk, then calls `dcn20_calculate_dlg_params`.
- Dependencies: includes resource and clk-manager headers plus `dcn20_fpu.h`; depends on kernel/DC structs (`dc`, `dc_state`, `clk_bw_params`) and DML helper APIs like `dml_init_instance`, `get_dispclk_calculated`, and `get_dppclk_calculated`.
- Integration role: this is the SoC policy layer above the generic DML calculators. It chooses effective IP/SOC parameters for DCN301, then invokes generic DML routines to produce clocks/watermarks/register timing.
- Risks: `dcn3_01_ip` and `dcn3_01_soc` are mutable globals, so updates are process-global. The comment says only pipe 0 voltage/clock fields are read for some calculations, which is a hidden convention. Watermark computation temporarily mutates `dml->soc` fields and restores only `dram_clock_change_latency_us`, not the other latency fields, so correctness depends on later overwrites or copy semantics. Many values are spreadsheet-derived constants.
- Study notes: compare this file against `dcn31_fpu.c` to see the evolution from fixed DDR tables and direct WM set construction toward newer SoC update flows.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.h`
- Purpose: declarations for the DCN301 FPU-side setup/calculation helpers.
- Important symbols: initialization/update entry points `dcn301_fpu_init_soc_bounding_box()` and `dcn301_fpu_update_bw_bounding_box()`, WM range programming helper `dcn301_fpu_set_wm_ranges()`, and full WM/DLG calculation entry `dcn301_fpu_calculate_wm_and_dlg()`.
- Dependencies: uses opaque external struct types from the wider display stack; no local includes are shown here.
- Integration role: header used by DCN301 resource/clock code to access the FPU-contained DML operations.
- Risks: interface exposes mutable SoC-global behavior without documenting thread/lifetime assumptions.
- Study notes: the public surface is small; most DCN301-specific behavior lives in the `.c` globals and helper routines.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.c`
- Purpose: DCN3.02 IP/SOC bounding-box definition and runtime clock-table remapping for DML.
- Important symbols: `dcn3_02_ip` and `dcn3_02_soc` define the baseline model; `dcn302_get_optimal_dcfclk_fclk_for_uclk()` derives bandwidth-limited optimal DCFCLK/FCLK from UCLK; `dcn302_fpu_update_bw_bounding_box()` synthesizes a final DCFCLK/UCLK state table by merging STA DCFCLK targets with runtime UCLK states, then reinitializes DML; `dcn302_fpu_init_soc_bounding_box()` patches a few latency values from BIOS.
- Dependencies: uses `dc`, `clk_bw_params`, BIOS VRAM info, clk manager VCO frequency, and DML entry `dml_init_instance`. Includes `dcn20_fpu.h` but this file itself only updates bounding data.
- Integration role: turns SMU/BIOs/runtime memory-clock data into the `soc.clock_limits[]` that downstream DML validation and register calculators consume.
- Risks: state synthesis is algorithmically dense and bounded by `MAX_NUM_DPM_LVL`/`DC__VOLTAGE_STATES`; overflow/ordering bugs would affect all downstream validation. Only runs when `memclk_mhz` exists in entry 0. Comments show some fields are placeholders (`?`) or TODOs, especially `min_dcfclk`.
- Study notes: key behavior is the merge of fixed DCFCLK STA targets `{694,875,1000,1200}` with per-UCLK optimal DCFCLK values, not a direct copy of the SMU table.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.h`
- Purpose: declaration header for DCN302 bounding-box initialization and update.
- Important symbols: `dcn302_fpu_init_soc_bounding_box()` and `dcn302_fpu_update_bw_bounding_box()`.
- Dependencies: relies on external display-core struct definitions.
- Integration role: gives DCN302 platform code access to the FPU-contained DML setup path.
- Risks: no WM/DLG calculation entry is declared here, so callers must know which generic path consumes the updated DML instance.
- Study notes: compared with DCN301/DCN31 headers, this is intentionally minimal because the file only owns SoC/IP table maintenance.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.c`
- Purpose: DCN3.03 variant of the runtime bounding-box update logic, closely related to DCN302 but with different IP/SOC defaults and one extra low-bandwidth handling case.
- Important symbols: `dcn3_03_ip`, `dcn3_03_soc`, `dcn303_get_optimal_dcfclk_fclk_for_uclk()`, `dcn303_fpu_update_bw_bounding_box()`, and `dcn303_fpu_init_soc_bounding_box()`.
- Dependencies: same pattern as DCN302: clock table, BIOS VRAM channel info, DML init, and generic DC infrastructure.
- Integration role: supplies DCN303-specific DML limits and derives the effective `soc.clock_limits[]` from runtime clocks for later validation/timing calculation.
- Risks: nearly duplicated logic from DCN302 means bug fixes can diverge. The special case in optimal-UCLK selection exists because all optimal DCFCLKs may fall below the smallest STA target; that indicates fragile assumptions about memory bandwidth ranges. Another DCN303-only tweak forces `dcfclk/fabricclk=100` for some low-memory states when `num_chans <= 4`, which is policy-heavy and easy to miss.
- Study notes: the main difference from DCN302 is not structure but the DCN303-specific fallback behavior for very low bandwidth parts and `odm_combine_4to1_supported = false`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.h`
- Purpose: public declarations for DCN303 bounding-box update/init helpers.
- Important symbols: `dcn303_fpu_update_bw_bounding_box()` and `dcn303_fpu_init_soc_bounding_box()`.
- Dependencies: opaque external display-core types.
- Integration role: lightweight hook from DCN303 resource code into the FPU/DML setup logic.
- Risks: same as the corresponding `.c`: callers depend on global mutable SoC/IP state managed elsewhere.
- Study notes: no extra DCN303-only utility functions are exposed; all special behavior is internal to the implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.c`
- Purpose: centralized FPU-only implementation for DCN3.1x family. It defines multiple SoC/IP tables (`dcn3_1`, `dcn3_15`, `dcn3_16`) and provides watermark, clock, DLG, and helper calculations that must stay inside FPU-enabled code.
- Important symbols: file-level doc comment defines the FPU containment contract. Global tables `dcn3_1_ip/soc`, `dcn3_15_ip/soc`, `dcn3_16_ip/soc` model three hardware variants. `dcn31_zero_pipe_dcc_fraction()` clears DCC zero-size fractions for a pipe. `dcn31_update_soc_for_wm_a()` and `dcn315_update_soc_for_wm_a()` inject WM-A latencies into DML, with DCN315 special-casing pstate support based on `DRAMClockChangeSupport`. `dcn31_calculate_wm_and_dlg_fp()` computes WM set A, derived clocks, DLG params, det allocations, and compbuf size. `dcn31_update_bw_bounding_box_fpu()`, `dcn315_update_bw_bounding_box_fpu()`, and `dcn316_update_bw_bounding_box_fpu()` remap runtime clock tables into each SoC model and reinitialize DML. Utility helpers `dcn_get_max_non_odm_pix_rate_100hz()` and `dcn_get_approx_det_segs_required_for_pstate()` expose rough capacity formulas.
- Dependencies: includes resource headers for multiple DCN31x variants plus `dcn20_fpu.h`; depends on `dc`, `dc_state`, `clk_bw_params`, DML `vba` tables, and generic DML getters such as `get_wm_*`, `get_dispclk_calculated`, `get_det_buffer_size_kbytes`, and `dcn20_calculate_dlg_params`.
- Integration role: this is the platform adaptation layer between runtime clocks/BIOS/debug knobs and the generic DML/DCN20 DLG calculator. It also pushes results back into `context->bw_ctx` and per-pipe resource state.
- Risks: substantial mutable global state; variant tables are hand-maintained and partly duplicated. Behavior depends on debug overrides, forced clocks, and DML VBA arrays. `dcn31_calculate_wm_and_dlg_fp()` mixes clock programming policy with watermark math and per-pipe det sizing, making regressions broad. Some low-power behavior is convention-based, such as zeroing clocks when no HUBP is active.
- Study notes: this file is best read in three slices: SoC/IP table definitions, WM/DLG calculation path, and bounding-box update path. DCN315 differs materially in pstate handling and in using max dispclk/dppclk across all states; DCN316 keeps the older closest-level remap style.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.h`
- Purpose: declarations and small constants for the DCN3.1x FPU module.
- Important symbols: default det/compressed-buffer constants for 3.1/3.15/3.16, public helpers for zeroing DCC fractions, updating WM-A SOC latencies, calculating WM/DLG, updating per-variant bounding boxes, estimating non-ODM pixel rate and det segments, and `dcn31x_populate_dml_pipes_from_context()`.
- Dependencies: uses many external display/DML struct types and an enum `dc_validate_mode`.
- Integration role: header aggregates the callable FPU-side surface for several closely related ASIC variants.
- Risks: mixed ownership in one header makes variant boundaries easy to blur; callers must select the right variant entry point themselves.
- Study notes: the constants here are not just defaults; they directly influence buffer sizing decisions in the `.c` SoC/IP tables.

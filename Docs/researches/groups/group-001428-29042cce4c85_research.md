## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.c`
- Purpose: defines the DCN2.0 hardware sequencer vtable wiring. `dcn20_hw_sequencer_construct()` installs public `dc->hwss` callbacks and private `dc->hwseq->funcs`.
- Important symbols: `dcn20_funcs` mixes DCN2.0-specific handlers (`dcn20_update_plane_addr`, `dcn20_enable_stream`, `dcn20_prepare_bandwidth`, writeback, DMData, VM/sys ctx, GSL flip control) with reused DCN1.0/DCE110 functions.
- Dependencies/integration: pulls implementations from `dce110`, `dcn10`, and `dcn20` hwseq layers; this file is glue, not logic-heavy. Integration point is the `struct dc` constructor path for ASIC-specific hw sequencing.
- Risks/study notes: behavior depends entirely on correct function-pointer composition. A few entries are explicitly `NULL` (`apply_ctx_for_surface`), so callers must tolerate missing hooks. This file is useful as the feature map for DCN2.0 capabilities.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.h`
- Purpose: minimal constructor declaration for the DCN2.0 hw sequencer.
- Important symbols: forward declaration of `struct dc`; `dcn20_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration: included by ASIC/resource construction code that selects DCN2.0 sequencing.
- Risks/study notes: no configuration or logic here; header guard naming matches DCN2.0.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.c`
- Purpose: implements DCN2.01-specific hw sequencing where DCN2.0 defaults are insufficient, especially plane address handling, init sequencing, MPCC manipulation, cursor/DMData programming, and DP unblank.
- Important symbols: `patch_address_for_sbs_tb_stereo()` rewrites stereo addresses for side-by-side/top-bottom 3D; `gpu_addr_to_uma()` and `plane_address_in_gpu_space_to_uma()` convert GPU addresses into UMA/MMHUB-visible addresses; `dcn201_update_plane_addr()` programs HUBP flip/address and maintains `plane_state->status`.
- Important symbols: `dcn201_init_hw()` is the main bring-up path. It initializes DCCG/clocks/link encoders, reads VM FB aperture via `read_mmhub_vm_setup()`, blanks active pipes through OPP DPG, resets DPP/MPC state, initializes HUBPs/pipe_ctxs, disconnects planes, initializes DWB/audio, and enables clock gating.
- Dependencies/integration: heavy use of `resource_pool` component vtables (`dccg`, `clk_mgr`, `timing_generator`, `hubp`, `dpp`, `mpc`, `audio`, `dio`). Relies on `dc->current_state->res_ctx.pipe_ctx[]` as mutable init scratch state.
- Risks: address conversion has debugger traps for unexpected address ranges/types; stereo address patching temporarily mutates plane state and restores it after programming; `dcn201_update_mpcc()` intentionally hardwires `mpcc_id = dpp_id` as a workaround, so MPCC allocation flexibility is intentionally constrained.
- Study notes: this file is a concrete example of how AMD DC init code sequences shared blocks: blank, lock TGs, reset DPPs/MPC, initialize HUBP/OPP associations, disconnect, unlock, then re-init timing/audio.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.h`
- Purpose: declares the DCN2.01 hwseq overrides implemented in `dcn201_hwseq.c`.
- Important symbols: exported hooks include `dcn201_init_hw`, `dcn201_update_plane_addr`, `dcn201_plane_atomic_disconnect`, `dcn201_update_mpcc`, cursor/DMData helpers, `dcn201_unblank_stream`, `dcn201_pipe_control_lock`, and `dcn201_init_blank`.
- Dependencies/integration: includes `hw_sequencer_private.h` to match function signatures used in hwseq vtables.
- Risks/study notes: header exposes only the override surface; the file list itself indicates DCN2.01 reuses most other behavior from older generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.c`
- Purpose: assembles the DCN2.01 vtable by combining DCN2.01 overrides with inherited DCE110/DCN1.0/DCN2.0 behavior.
- Important symbols: `dcn201_funcs` switches `init_hw`, `update_plane_addr`, `unblank_stream`, `pipe_control_lock`, `set_dmdata_attributes`, and `set_cursor_attribute` to DCN2.01 implementations. `dcn201_private_funcs` replaces pipe programming/MPCC/init blank paths and leaves some newer features `NULL`.
- Dependencies/integration: depends on `dcn201_hwseq.h` plus earlier generation hwseq headers. `dcn201_hw_sequencer_construct()` is the install point.
- Risks/study notes: this generation disables or omits several hooks relative to DCN2.0 (`power_down_on_boot`, stream gating, DSC power gating, ODM update), which is a useful clue when comparing feature support across ASICs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.h`
- Purpose: declaration header for installing DCN2.01 hw sequencing.
- Important symbols: `dcn201_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration: consumed during DC ASIC/resource initialization.
- Risks/study notes: no logic; standard constructor-only header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.c`
- Purpose: adds DCN2.1-specific power-management, address-space initialization, ABM/DMUB backlight control, and a platform workaround.
- Important symbols: `dcn21_init_sys_ctx()` fills `dcn_hubbub_phys_addr_config` from `dc_phy_addr_space_config` and refreshes MMHUB page-table base from registers; `dcn21_s0i3_golden_init_wa()` gates a Renoir workaround on DCCG state.
- Important symbols: `dcn21_optimize_pwr_state()` / `dcn21_exit_optimized_pwr_state()` are thin wrappers around `clk_mgr->update_clocks()`. `dcn21_PLAT_58856_wa()` toggles DPMS around monitor-off HDMI hotplug to avoid PHY PLL hangs.
- Important symbols: ABM path is split between direct ABM ops and DMUB command submission: `dcn21_dmub_abm_set_pipe()`, `dmub_abm_set_backlight()`, `dcn21_set_abm_immediate_disable()`, `dcn21_set_pipe()`, `dcn21_set_backlight_level()`. `dcn21_is_abm_supported()` rejects streams participating in ODM splits.
- Dependencies/integration: uses DMUB command structures, `link_service`, `abm`, `panel_cntl`, `dmcu`, `dccg`, and `hubbub`.
- Risks/study notes: ABM behavior depends on whether `dmcu` exists and whether `abm->funcs->set_pipe_ex` is implemented. The explicit workaround functions show that power/link sequencing bugs are handled in hwseq, not only in link code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.h`
- Purpose: declares DCN2.1 hwseq-specific helpers, mostly around system context and ABM/power-state handling.
- Important symbols: `dcn21_init_sys_ctx`, `dcn21_s0i3_golden_init_wa`, `dcn21_optimize_pwr_state`, `dcn21_exit_optimized_pwr_state`, `dcn21_PLAT_58856_wa`, ABM functions, and `dcn21_is_abm_supported`.
- Dependencies/integration: shared through hwseq vtable assignments in `dcn21_init.c`.
- Risks/study notes: function list itself highlights the main DCN2.1 deltas: power state optimization and panel/ABM control.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.c`
- Purpose: installs the DCN2.1 hardware sequencer by mostly reusing DCN2.0 behavior plus a handful of DCN2.1 overrides.
- Important symbols: public vtable adds `init_sys_ctx`, `optimize_pwr_state`, `exit_optimized_pwr_state`, `set_backlight_level`, `set_abm_immediate_disable`, `set_pipe`, and `is_abm_supported`. Private vtable adds `s0i3_golden_init_wa` and `PLAT_58856_wa`.
- Dependencies/integration: composes implementations from `dce110`, `dcn10`, `dcn20`, and `dcn21`.
- Risks/study notes: this is another feature matrix file. Comparing it to DCN2.0 shows DCN2.1 is mostly evolutionary, especially around power management and ABM.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.h`
- Purpose: constructor prototype for DCN2.1 hwseq install.
- Important symbols: `dcn21_hw_sequencer_construct`.
- Dependencies/integration: included by ASIC init code.
- Risks/study notes: comment guard typo in footer references DCN20, but preprocessor guard symbol itself is DCN21-specific.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.c`
- Purpose: major DCN3.0 implementation file covering color pipeline programming, writeback, init, infoframes/AVMUTE/DMData, MALL idle-power optimization, bandwidth prep, pending-update waits, and underflow debug capture.
- Important symbols: `dcn30_log_color_state()` dumps DPP and MPC color state/capabilities. `dcn30_set_blend_lut`, `dcn30_set_input_transfer_func`, `dcn30_program_gamut_remap`, and `dcn30_set_output_transfer_func()` program DPP/MPC LUTs, 3D LUT, shaper, and gamut matrices.
- Important symbols: writeback pipeline is managed by `dcn30_set_writeback()`, `dcn30_update_writeback()`, `dcn30_enable_writeback()`, `dcn30_disable_writeback()`, `dcn30_program_all_writeback_pipes_in_tree()`, plus `dcn30_mmhubbub_warmup()` for VM buffer warmup.
- Important symbols: `dcn30_init_hw()` is the DCN3.0 bring-up path and adds link-active/FEC detection, seamless-boot-aware pipe init, panel/ABM init, watermarks, hard max memclk, CRB init, and DMUB capability query.
- Important symbols: `dcn30_apply_idle_power_optimizations()` is a dense DMUB/MALL policy function. It handles no-memory-request optimization, MALL eligibility checks, cursor copy into cached memory, and timer derivation from refresh/stutter period.
- Dependencies/integration: broad coupling to `dccg`, `clk_mgr`, `hubbub`, `dpp`, `mpc`, `dwbc`, `mcif_wb`, `stream_enc`, `timing_generator`, `panel_cntl`, DMUB service, and link service.
- Risks: many feature gates depend on runtime capability bits and function-pointer presence. Several paths use `ASSERT`/`BREAK_TO_DEBUGGER` on mismatches. MALL enablement is eligibility- and timing-sensitive; incorrect timer calculations or stream assumptions could affect idle stability.
- Study notes: this file is the best reference in the subset for DCN3-era feature expansion beyond basic display sequencing: advanced color, writeback, DMUB collaboration, MALL, and underflow observability.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.h`
- Purpose: declaration surface for DCN3.0 hwseq-specific functionality.
- Important symbols: prototypes cover init, writeback lifecycle, MALL warmup/eligibility, color programming, AVMUTE/infoframe/DMData, power optimization, bandwidth preparation, pending-update wait, and underflow debug extraction.
- Dependencies/integration: included by `dcn30_init.c` and later generations that reuse DCN3.0 logic.
- Risks/study notes: header shows which DCN3.0 behaviors become reusable building blocks for DCN3.01/DCN3.1/DCN3.14.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.c`
- Purpose: installs the DCN3.0 hardware sequencer function tables.
- Important symbols: public table adopts new DCN3.0 behaviors such as `update_info_frame`, `disable_pixel_data`, writeback ops, `program_dmdata_engine`, MALL idle optimizations, hardware release, and underflow debug hooks. Private table adds DCN3.0 input/output transfer programming and writeback-tree programming.
- Dependencies/integration: composes `dcn30_hwseq` with earlier DCE/DCN helpers and DCN2.1 ABM functions.
- Risks/study notes: this is the inheritance boundary where DCN3.0 begins to substitute color and power-management logic instead of only overriding a few isolated hooks.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.h`
- Purpose: constructor declaration for DCN3.0 hwseq installation.
- Important symbols: `dcn30_hw_sequencer_construct`.
- Dependencies/integration: standard install header.
- Risks/study notes: no executable logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_hwseq.c`
- Purpose: placeholder translation unit for DCN3.01 hwseq-specific code.
- Important symbols: only local register/field macros are defined; no functions are implemented in the visible snippet.
- Dependencies/integration: includes `core_types.h`, `dce_hwseq.h`, `reg_helper.h`, and its own header.
- Risks/study notes: visible code suggests DCN3.01 has no standalone hwseq logic in this file and instead mostly reuses DCN3.0 via `dcn301_init.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_hwseq.h`
- Purpose: empty DCN3.01 hwseq header shell.
- Important symbols: only includes `hw_sequencer_private.h`; no declarations.
- Dependencies/integration: allows version-specific include structure without adding new APIs.
- Risks/study notes: the absence of declarations reinforces that DCN3.01 mostly inherits behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_init.c`
- Purpose: installs a DCN3.01 hwseq vtable, largely cloning DCN3.0/DCN2.1 behavior with a few selected hooks.
- Important symbols: `dcn301_funcs` keeps DCN3.0 color/infoframe/writeback paths but uses `dcn10_init_hw`, `dcn10_power_down_on_boot`, DCN2.0 bandwidth/update code, and DCN2.1 optimized power-state hooks. `wait_for_all_pending_updates` is reused from DCN3.0.
- Dependencies/integration: no custom private implementation file is needed; it wires earlier-generation functions directly.
- Risks/study notes: this file is essentially the compatibility matrix for DCN3.01. Since `dcn301_hwseq.c` is empty, this vtable is the real substantive content for the generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_init.h`
- Purpose: constructor declaration for DCN3.01 hwseq.
- Important symbols: `dcn301_hw_sequencer_construct`.
- Dependencies/integration: standard generation-selection hook.
- Risks/study notes: footer comment mentions DCN30, likely copied text only.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.c`
- Purpose: implements DCN3.02-specific power-gating control for DPP, HUBP, and DSC blocks using per-domain registers.
- Important symbols: `dcn302_dpp_pg_control()`, `dcn302_hubp_pg_control()`, and `dcn302_dsc_pg_control()` map instance numbers to `DOMAIN*_PG_CONFIG/STATUS` registers, set `POWER_GATE`, and poll `PGFSM_PWR_STATUS`.
- Dependencies/integration: depends on register helpers/macros, `struct dce_hwseq`, and `dc->debug` power-gating disable flags. DSC path temporarily enables `DC_IP_REQUEST_CNTL.IP_REQUEST_EN`.
- Risks: invalid instance IDs hit `BREAK_TO_DEBUGGER()`. Gating is skipped if the relevant register reads as zero, implying platform-dependent register presence. DSC flow must restore IP request enable state correctly.
- Study notes: this is a clean example of generation-specific register-level specialization layered on top of a reused higher-level hwseq.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.h`
- Purpose: declares DCN3.02 power-gating helpers.
- Important symbols: DPP/HUBP/DSC PG control prototypes.
- Dependencies/integration: included by `dcn302_init.c`.
- Risks/study notes: narrow, register-level specialization header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.c`
- Purpose: adapts the DCN3.0 hwseq to DCN3.02 by overriding only power-gating hooks.
- Important symbols: `dcn302_hw_sequencer_construct()` first calls `dcn30_hw_sequencer_construct(dc)` and then rewrites `dc->hwseq->funcs.{dpp_pg_control,hubp_pg_control,dsc_pg_control}`.
- Dependencies/integration: depends on DCN3.0 base constructor and DCN3.02 register-level PG handlers.
- Risks/study notes: extremely focused override model; useful as a template for later minor-generation deltas.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.h`
- Purpose: declaration header for DCN3.02 constructor.
- Important symbols: `dcn302_hw_sequencer_construct`.
- Dependencies/integration: standard include-only role.
- Risks/study notes: no logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.c`
- Purpose: implements DCN3.03 no-op power-gating hooks because this generation removes the relevant PG registers.
- Important symbols: `dcn303_dpp_pg_control`, `dcn303_hubp_pg_control`, `dcn303_dsc_pg_control`, and `dcn303_enable_power_gating_plane` all explicitly ignore arguments.
- Dependencies/integration: only depends on hwseq types; all logic is deliberate no-op behavior.
- Risks/study notes: important semantic difference from DCN3.02/3.1: callers still invoke PG hooks, but hardware register programming is intentionally absent. This protects shared code from needing per-generation conditionals everywhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.h`
- Purpose: declares the DCN3.03 no-op power-gating API surface.
- Important symbols: prototypes for DPP/HUBP/DSC PG control and plane PG enable.
- Dependencies/integration: used by `dcn303_init.c`.
- Risks/study notes: header exists to preserve interface compatibility even though implementations are stubs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.c`
- Purpose: customizes the DCN3.0 hwseq for DCN3.03 by swapping in no-op PG handlers.
- Important symbols: `dcn303_hw_sequencer_construct()` delegates to `dcn30_hw_sequencer_construct()` and overrides `dpp_pg_control`, `hubp_pg_control`, `dsc_pg_control`, and `enable_power_gating_plane`.
- Dependencies/integration: tight reuse of DCN3.0 base behavior with only PG differences.
- Risks/study notes: a good contrast with `dcn302_init.c`; same extension mechanism, opposite hardware capability assumption.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.h`
- Purpose: constructor declaration for DCN3.03 hwseq.
- Important symbols: `dcn303_hw_sequencer_construct`.
- Dependencies/integration: standard header role.
- Risks/study notes: no logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.c`
- Purpose: implements DCN3.1-specific init, power-gating, backend reset, HPO control, static-screen handling, Z10 save/restore, address-space init, and DMUB backlight control.
- Important symbols: `enable_memory_low_power()` centralizes optional low-power programming for DMCU ERAM, OPTC, VGA memory, MPC memory, and VPG shutdown. `dcn31_init_hw()` extends DCN3.0 init with endpoint-type filtering, optional ODM-related eDP blanking, HPO setup, and conditional CRB init.
- Important symbols: `dcn31_dsc_pg_control`, `dcn31_enable_power_gating_plane`, and `dcn31_hubp_pg_control` provide generation-specific gating with root-clock optimization awareness. `dcn31_update_info_frame()` routes DP infoframes through HPO DP stream encoders for 128b/132b links.
- Important symbols: `dcn31_z10_save_init()` / `dcn31_z10_restore()` use DMUB idle-opt commands. `dcn31_init_sys_ctx()` converts GART base addresses when they are MC-relative. `dcn31_reset_hw_ctx_wrap()` and helper `dcn31_reset_back_end_for_pipe()` tear down backend state, blank/disable streams, handle eDP/DSC/audio/resource cleanup, and power down old clock sources when reprogramming.
- Dependencies/integration: strong coupling to `link_service`, `clock_source`, `hubbub`, `timing_generator`, `stream_enc`/HPO stream enc, `panel_cntl`, `dmub_srv`, `dmcu`, and current/new `dc_state` comparisons.
- Risks: reset logic is sequencing-sensitive and manipulates live hardware state plus `dc->current_state`. There are several workaround flags (`skip_blank_stream`, seamless/fast boot, smart mux, DDS) that complicate reasoning. Backlight path always sets ABM pipe via DMUB before issuing non-AUX backlight commands.
- Study notes: this is the most instructive file in the subset for state-transition teardown and modern link/HPO-aware reset behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.h`
- Purpose: declaration surface for DCN3.1-specific hwseq behavior.
- Important symbols: prototypes for init, DSC/HUBP/plane PG control, infoframe update, Z10 save/restore, sys ctx init, reset wrapper, backlight level, HPO setup, and static-screen control.
- Dependencies/integration: used by `dcn31_init.c` and later generations that inherit pieces of DCN3.1 behavior.
- Risks/study notes: presence of `dcn31_is_abm_supported` and `dcn31_init_pipes` declarations without visible implementations here implies reuse or implementation elsewhere outside the provided subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.c`
- Purpose: installs the DCN3.1 hwseq function tables.
- Important symbols: public vtable swaps in `dcn31_init_hw`, `dcn31_update_info_frame`, `dcn31_init_sys_ctx`, Z10 hooks, static-screen control, HPO setup, and underflow debug. Private vtable swaps in `dcn31_reset_hw_ctx_wrap`, `dcn31_enable_power_gating_plane`, `dcn31_hubp_pg_control`, `dcn31_dsc_pg_control`, and HPO setup.
- Dependencies/integration: reuses a wide base of DCN2.0/DCN2.1/DCN3.0 helpers while inserting DCN3.1-only reset/power behavior.
- Risks/study notes: note the split where public `set_backlight_level` still points to `dcn21_set_backlight_level`, not `dcn31_set_backlight_level`; the latter exists in the hwseq file but is not selected here in the visible table.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.h`
- Purpose: constructor declaration for DCN3.1 hwseq install.
- Important symbols: `dcn31_hw_sequencer_construct`.
- Dependencies/integration: included by ASIC construction code.
- Risks/study notes: no executable content.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.c`
- Purpose: implements DCN3.14-specific ODM/DSC handling, pixel-rate-divider calculation, FIFO/DCCG/DIO resync, link-disable workaround, DPP root-clock control, and DPP/DSC PG control.
- Important symbols: `update_dsc_on_stream()` configures per-pipe DSC blocks and OPTC DSC state across ODM chains; `get_odm_config()` walks `prev_odm_pipe`/`next_odm_pipe`; `dcn314_update_odm()` programs ODM combine/bypass, out-rate control, OPP pipe clocks, and DSC disconnect cleanup.
- Important symbols: `dcn314_calculate_dccg_k1_k2_values()` derives DCCG pixel rate dividers from signal type, YCbCr420, two-pixels-per-container, and ODM factor; `dcn314_calculate_pix_rate_divider()` stores those factors in the master pipe context.
- Important symbols: `dcn314_resync_fifo_dccg_dio()` temporarily disables eligible OTGs, resets sync context, triggers DCCG FIFO resync, then restores ODM config and re-enables CRTCs. `dcn314_disable_link_output()` wraps link disable with eDP backlight/DMCU PHY handling and applies `apply_symclk_on_tx_off_wa()` to preserve PHY-generated SYMCLK when OTG still references it.
- Dependencies/integration: depends on resource ODM helpers, DCCG root-clock interfaces, link HWSS lookup, stream encoder FIFO state, current vs pending `dc_state`, and DSC/OPTC/DPP block vtables.
- Risks: ODM/DSC sequencing is complex and multi-pipe. Incorrect slice width or RMU/DSC assumptions could break split-stream output. The SYMCLK workaround intentionally reprograms PHY clocks after disable-link to maintain OTG dependencies; that is fragile but clearly documented.
- Study notes: this is the richest minor-generation specialization in the subset and a strong reference for how AMD layers targeted hardware workarounds over the shared hwseq framework.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.h`
- Purpose: declares DCN3.14-specific ODM, PG, divider, resync, and link-disable helpers.
- Important symbols: exported functions include `dcn314_update_odm`, `dcn314_dsc_pg_control`, `dcn314_enable_power_gating_plane`, `dcn314_calculate_dccg_k1_k2_values`, `dcn314_calculate_pix_rate_divider`, `dcn314_resync_fifo_dccg_dio`, `dcn314_dpp_root_clock_control`, `dcn314_disable_link_output`, and `dcn314_dpp_pg_control`.
- Dependencies/integration: consumed by `dcn314_init.c`.
- Risks/study notes: header makes clear DCN3.14’s main deltas are ODM/clocking/link sequencing, not a wholesale hwseq rewrite.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.c`
- Purpose: installs the DCN3.14 hwseq tables by combining DCN3.1 init/reset behavior with DCN3.14-specific ODM, divider, PG, and link-disable hooks.
- Important symbols: public vtable overrides `disable_link_output` and `calculate_pix_rate_divider`; private vtable overrides `enable_power_gating_plane`, `dpp_root_clock_control`, `dpp_pg_control`, `update_odm`, `dsc_pg_control`, `calculate_dccg_k1_k2_values`, and `resync_fifo_dccg_dio`.
- Dependencies/integration: heavily reuses DCN3.0/DCN3.1 common behavior while selectively replacing hardware-sensitive pieces.
- Risks/study notes: this file shows the intended extension style for new ASICs: keep high-level flow, swap only the hooks affected by hardware topology or clocking differences.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.h`
- Purpose: constructor declaration for DCN3.14 hwseq.
- Important symbols: `dcn314_hw_sequencer_construct`.
- Dependencies/integration: standard generation install hook.
- Risks/study notes: no logic.

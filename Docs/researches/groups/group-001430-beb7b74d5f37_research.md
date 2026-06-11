## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_hwseq.c`
- Purpose: main DCN4.01 hardware sequencer implementation. It owns display bring-up/teardown, pipe/ODM programming, LUT/color setup, cursor programming, bandwidth transitions, DMUB/FAMS2 coordination, and a newer sequence-building path (`hwss_add_*`) alongside direct register/function programming.
- Important symbols/configuration: `dcn401_init_hw`, `dcn401_enable_stream_timing`, `dcn401_enable_stream`, `dcn401_program_pipe`, `dcn401_program_pipe_sequence`, `dcn401_detect_pipe_changes`, `dcn401_prepare_bandwidth`, `dcn401_optimize_bandwidth`, `dcn401_apply_idle_power_optimizations`, `dcn401_set_mcm_luts`, `dcn401_set_output_transfer_func`, `dcn401_set_cursor_position`, `dcn401_update_odm(_sequence)`, `dcn401_plane_atomic_*_sequence`. Behavior is heavily gated by `dc->debug`, `dc->config`, `dc->caps`, `dc->current_state`, pipe `update_flags`, and function-pointer presence on `dccg`, `hubbub`, `hubp`, `dpp`, `opp`, `tg`, `mpc`, `clk_mgr`, `dmub_srv`.
- Dependencies: deep coupling to AMD DC core objects (`dc`, `dc_state`, `pipe_ctx`, `resource_pool`) and subsystem vtables. Uses DCCG/clock manager for pixel/divider and clock changes, HUBBUB/HUBP/DPP/MPC/OPP/TG for per-pipe programming, link services/encoders for DP/TMDS/eDP setup, DMUB for CAB/FAMS2/HW-lock messaging, and helper logic from earlier generations (`dcn32`, `dcn30`, `dcn20`, `dce110`).
- Integration role: this is the execution layer below atomic state construction and bandwidth validation. `dcn401_program_front_end_for_ctx` and `dcn401_post_unlock_program_front_end` consume `update_flags` and coordinate blanking, MPCC disconnects, DET programming, plane enable/disable, phantom/SubVP handling, writeback, and post-unlock sequencing. The sequence variants mirror direct programming so the driver can batch hardware operations into `block_sequence_state`.
- Risks: many paths rely on implicit invariants such as “MPCC instance equals HUBP instance”, top-pipe/ODM topology consistency, and `current_state` matching pipe indices. There is extensive state mutation during sequencing (`pipe_ctx->stream = NULL`, `gsl_group`, `mpcc_disconnect_pending`), so ordering bugs can be destructive. Null checks are inconsistent: many vtable calls are guarded, some are assumed valid. Timing-sensitive workarounds exist for 3DLUT fast-load, DCC metadata propagation, DET update waits, and P-state/FAMS2 transitions, indicating fragile hardware interactions.
- Study notes: read in clusters rather than top-to-bottom: initialization/boot (`init_hw`, min clocks), color pipeline (`program_gamut_remap`, `set_mcm_luts`, transfer funcs), stream timing/link enable, front-end state application (`detect_pipe_changes`, `program_pipe`, `program_front_end_for_ctx`), then sequence-based mirrors. The direct and `_sequence` forms are the clearest way to see the driver’s migration toward declarative hardware programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_hwseq.h`
- Purpose: public declaration surface for DCN4.01 hwseq code plus a few local enums/structs used by power-state logic.
- Important symbols/configuration: exports nearly every direct and sequence entrypoint implemented in `dcn401_hwseq.c`, including stream/timing enable, ODM updates, bandwidth control, plane atomic sequencing, writeback sequencing, GSL setup, MALL programming, recovery verification, and DMUB hardware locking. Defines `enum ips_ono_state` and `struct ips_ono_region_state`.
- Dependencies: includes core DC types (`core_types.h`, `dc.h`, `dc_stream.h`) and sequencing internals (`hw_sequencer_private.h`, `hwss/hw_sequencer.h`, `dcn401_dccg.h`), so it sits at the boundary between generic display core code and DCN4.01-specific back-end logic.
- Integration role: central contract consumed by the DCN4.01 init file and likely by neighboring implementation units; it exposes both runtime operations and sequence-builder helpers that populate `hw_sequencer_funcs` / `hwseq_private_funcs`.
- Risks: the header is large and tightly mirrors implementation details, so API drift is a maintenance hazard. Several declarations expose sequencing internals directly, increasing coupling between generation-specific code and generic HWSS infrastructure.
- Study notes: use this as an index into `dcn401_hwseq.c`; functions are grouped loosely by lifecycle, bandwidth, plane sequencing, and recovery.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_init.c`
- Purpose: wires DCN4.01 function tables into the generic display core by populating `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`.
- Important symbols/configuration: `dcn401_funcs`, `dcn401_private_funcs`, `dcn401_hw_sequencer_init_functions`. The tables mix DCN4.01 implementations with reused code from `dce110`, `dcn10`, `dcn20`, `dcn21`, `dcn30`, `dcn31`, `dcn32`, and `dcn35`.
- Dependencies: depends on many generation headers because DCN4.01 selectively inherits older helpers. Examples visible here: front-end/context application from older generations, DCN4.01-specific sequencing and bandwidth logic, DCN3.2 phantom/MALL helpers, and DCE-era link/backlight/power primitives.
- Integration role: this file defines the actual behavior surface the rest of the driver calls. It shows which operations are generation overrides versus inherited defaults. Notably, DCN4.01 opts into sequence-based variants for plane disconnect/power-down, pipe programming, MPCC wait, ODM update, MALL programming, and HW-lock/recovery paths.
- Risks: function table composition is easy to break because semantics come from multiple generations. A wrong assignment here silently changes runtime behavior even when implementation files are correct.
- Study notes: this is the fastest map for understanding “what is new in DCN4.01.” Compare entries bound to `dcn401_*` against reused legacy functions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_init.h`
- Purpose: minimal init header exposing `dcn401_hw_sequencer_init_functions`.
- Important symbols/configuration: only forward-declares `struct dc` and the init function.
- Dependencies: intentionally tiny; used to avoid pulling all hwseq internals into callers.
- Integration role: entrypoint for generation-specific hw sequencer registration.
- Risks: none apparent beyond standard header/implementation synchronization.
- Study notes: this file is only meaningful together with `dcn401_init.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_hwseq.c`
- Purpose: DCN4.2 hardware-sequencer implementation layer. It reuses large portions of DCN4.01 but adds DCN4.2-specific init, MPCC blending behavior, RMCM/3DLUT programming, driver-managed power gating, root-clock control, stereo setup, and broader DMUB HW-lock requirements.
- Important symbols/configuration: `dcn42_init_hw`, `dcn42_update_mpcc`, `dcn42_program_cm_hist`, `dcn42_set_mcm_luts`, `dcn42_program_rmcm_luts`, `dcn42_prepare_bandwidth`, `dcn42_optimize_bandwidth`, `dcn42_calc_blocks_to_gate`, `dcn42_calc_blocks_to_ungate`, `dcn42_hw_block_power_up/down`, `dcn42_root_clock_control`, `dcn42_dmub_hw_control_lock(_fast)`, `dcn42_setup_stereo`, `dcn42_power_down_on_boot`. Visible config points include `dc->debug.ignore_pg`, `enable_pg_cntl_debug_logs`, `disable_clock_gate`, `disable_boot_optimizations`, `fams2_config`, and resource-acquisition bitmaps in `context->res_ctx`.
- Dependencies: imports `dcn401_hwseq.h` and calls many DCN4.01 functions directly, so this file is an extension rather than a clean fork. It also relies on `pg_cntl` power-gating interfaces, RMCM-capable MPC/HUBP hooks, and DCN35/DCN314 helpers for release, disable-plane, root clocks, and FIFO resync.
- Integration role: adapts the generic HWSS lifecycle for hardware with explicit per-block power gating and new RMCM capabilities. `dcn42_prepare_bandwidth` ungates/powers up required blocks before delegating to `dcn401_prepare_bandwidth`; `dcn42_optimize_bandwidth` does the reverse afterward. RMCM logic extends the MCM LUT path when `cm->flags.bits.rmcm_enable` and DMA 3DLUT are active.
- Risks: the power-gating logic depends on accurate resource accounting across `current_state`, `context`, and link status; mistakes can gate live hardware. `dcn42_init_hw` is largely copied from DCN4.01 with small deltas, so divergence bugs are likely. RMCM support has several TODO/ASSERT paths and assumes specific function-pointer support from MPC/HUBP. Comments note skipped driver PG domains and non-sequential ONO behavior, which suggests hardware policy constraints outside this file.
- Study notes: read this as a delta over `dcn401_hwseq.c`. The most novel material is the PG state computation (`pg_block_update` arrays), the MPCC alpha-width change (`0xfff` vs `0xff`), and RMCM fast-load flow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_hwseq.h`
- Purpose: declaration header for DCN4.2-specific hwseq additions.
- Important symbols/configuration: exposes init, MPCC update, CM histogram programming, RMCM/MCM LUT functions, bandwidth/PG helpers, root-clock control, DMUB lock helpers, stereo setup, and boot power-down.
- Dependencies: includes `dc.h` and `hw_sequencer_private.h`; unlike the DCN4.01 header it is narrower and focused on DCN4.2 deltas.
- Integration role: defines the entrypoints consumed by `dcn42_init.c` and separates DCN4.2-only behavior from reused DCN4.01 code.
- Risks: the header mixes high-level lifecycle functions with low-level PG primitives, so callers must understand sequencing expectations.
- Study notes: best used alongside `dcn42_init.c` to see which of these hooks are actually installed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.c`
- Purpose: binds DCN4.2 behavior into the core function tables.
- Important symbols/configuration: `dcn42_funcs`, `dcn42_private_funcs`, `dcn42_hw_sequencer_init_functions`. Many hooks still point to DCN4.01 functions; DCN4.2 overrides init, power-down-on-boot, bandwidth prepare/optimize, stereo, hardware release, DMUB locking, PG control, MPCC update, CM histogram, and some root-clock/private helpers.
- Dependencies: combines implementations from DCE110, DCN10/20/21/30/31/32/314/35, plus DCN4.01 and DCN4.2 modules. The table clearly shows DCN4.2 leans on older non-sequence paths more than DCN4.01 does.
- Integration role: authoritative feature map for DCN4.2. It reveals that direct plane enable/disable is upgraded to DCN35 implementations, while several sequence-based DCN4.01 hooks are not installed here. It also shows where driver PG enters through `hw_block_power_up/down`, `root_clock_control`, and block-calculation callbacks.
- Risks: table mismatches are especially easy here because DCN4.2 mixes reused DCN4.01 code with newer DCN35/DCN314 helpers. The absence of some DCN4.01 sequence hooks in this table means behavior differences may be subtle and distributed.
- Study notes: compare against `dcn401_init.c` to see the generation jump. The differences in `disable_plane`, `set_drr`, `set_static_screen_control`, power-release path, and PG callbacks are the highest-value lines.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.h`
- Purpose: minimal declaration for DCN4.2 hw sequencer registration.
- Important symbols/configuration: only `dcn42_hw_sequencer_init_functions`.
- Dependencies: just forward declaration of `struct dc`.
- Integration role: compile-time hook for selecting DCN4.2 function-table initialization.
- Risks: header guard comment ends with `__DC_DCN401_INIT_H__`, which looks like a copy/paste comment mismatch, though the actual macro name is `__DC_DCN42_INIT_H__`.
- Study notes: negligible standalone value; use it as the entry header for `dcn42_init.c`.

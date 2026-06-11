## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.c`
- Purpose: DCN3.2 hardware-sequencer implementation for power gating, MALL/CAB idle optimizations, SubVP/phantom handling, DSC/ODM programming, transfer functions, link disable/unblank, and boot-time HW init.
- Important symbols/configuration: `dcn32_apply_idle_power_optimizations()` builds DMUB CAB commands; `dcn32_update_force_pstate()/update_mall_sel()/program_mall_pipe_config()` manage SubVP/FPO/MALL; `dcn32_init_hw()` is the main bring-up path; `dcn32_update_dsc_on_stream()` and `dcn32_update_odm()` coordinate DSC and ODM slices; many paths are gated by `dc->debug.*`, DMUB caps, PSR state, and `safe_to_disable`.
- Dependencies/integration: heavy use of function-pointer subsystems (`clk_mgr`, `dccg`, `hubbub`, `hubp`, `mpc`, `tg`, `link_enc`, `panel_cntl`, `dmub_srv`); calls older-gen helpers (`dcn20_prepare_bandwidth`, `dce110_*`, `dcn20_*`) and wires state through `dc_state`, `pipe_ctx`, `resource_pool`, and DMUB inbox/ringbuffer messages.
- Risks/study notes: logic is stateful and ordering-sensitive; visible review points include `dcn32_subvp_pipe_control_lock()` reusing `pipe_mall_type` inside an unlock loop without recomputation, `dcn32_update_mall_sel()` keeping `cache_cursor` sticky across pipes, and multiple “wait/disable/re-enable” sequences where mismatched current/new context could cause hard-to-debug display hangs or phantom-pipe regressions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.h`
- Purpose: public/private prototype surface for the DCN3.2 sequencer implementation.
- Important symbols/configuration: exports the notable control points from the `.c` file, including idle optimizations, SubVP locking, MALL/DSC/ODM management, bandwidth prep, topology checks, blanking, and link disable.
- Dependencies/integration: includes `hw_sequencer_private.h`, so these declarations feed both the global `hwss` vtable and the lower-level `hwseq->funcs` table set up elsewhere.
- Risks/study notes: header exposes one prototype not shown in the implementation here, `dcn32_cab_for_ss_control()`, so its definition must exist outside this subset or this is drift to verify.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.c`
- Purpose: assembles the DCN3.2 function tables by mixing reused DCE/DCN1x/DCN2x/DCN3x routines with DCN3.2-specific hooks.
- Important symbols/configuration: `dcn32_funcs` is the user-facing `hw_sequencer_funcs` table; `dcn32_private_funcs` is the lower-level `hwseq_private_funcs`; DCN3.2 overrides are concentrated around idle power, SubVP/phantom, MALL, DSC, ODM, pixel-rate calculation, and HW init.
- Dependencies/integration: explicitly shows inheritance strategy across generations, e.g. `dce110_apply_ctx_to_hw`, `dcn20_program_front_end_for_ctx`, `dcn31_set_static_screen_control`, and DCN3.2-specific entries such as `dcn32_update_dsc_pg`.
- Risks/study notes: function-table composition is the architectural center of this codepath; study this file first when tracing behavior because a “DCN32 bug” may actually resolve into reused older-gen logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.h`
- Purpose: minimal constructor declaration for wiring the DCN3.2 sequencer into a `struct dc`.
- Important symbols/configuration: `dcn32_hw_sequencer_init_functions(struct dc *dc)`.
- Dependencies/integration: consumed by ASIC/resource construction code that chooses the proper sequencer generation.
- Risks/study notes: no policy here; value is purely as an entry point to the function-table binding in `dcn32_init.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.c`
- Purpose: DCN3.5 sequencer implementation focused on newer power-gating/root-clock control, updated HW init, cursor offload, DRR/static-screen control, and revised ODM/DSC/link handling.
- Important symbols/configuration: `dcn35_init_hw()` adds `pg_cntl`/root-clock concerns; `dcn35_calc_blocks_to_gate/ungate()` compute per-block PG state; `dcn35_hw_block_power_up/down()` and `dcn35_root_clock_control()` implement ONO sequencing; cursor offload uses shared DMUB memory via `dcn35_begin/commit/update_cursor_offload_*`; idle optimizations are restricted to active embedded-panel PSR/replay cases.
- Dependencies/integration: builds on `pg_cntl`, `dccg`, `dmub_srv`, `timing_generator`, `hpo_dp_stream_enc`, `link_srv`, and many inherited helpers from `dcn20`, `dcn31`, and `dcn32`; visible separation exists between front-end PG, root clocks, and DMUB-assisted idle optimization.
- Risks/study notes: `hpo_frl_stream_enc_acquired` is declared but never set in both gate/ungate calculations, suggesting incomplete or vestigial FRL accounting; cursor-offload code is ABI-like shared-memory programming and is highly sensitive to write-index ordering and pipe ownership.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.h`
- Purpose: prototype surface for DCN3.5-specific HW sequencing and power-gating/root-clock operations.
- Important symbols/configuration: exposes PG/block calculators, root clock control, DRR/static-screen/long-vblank helpers, cursor offload entry points, and updated link/idle-power functions.
- Dependencies/integration: includes `hw_sequencer_private.h`, indicating these APIs are consumed by the same function-table mechanism as earlier generations.
- Risks/study notes: duplicates the `dcn35_dsc_pg_control()` declaration, a harmless but visible header hygiene issue worth cleaning when touching this area.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.c`
- Purpose: constructs the DCN3.5 function tables, selecting new DCN3.5 behaviors where hardware topology/power sequencing differs from DCN3.2.
- Important symbols/configuration: `dcn35_funcs` switches to `dcn35_init_hw`, `dcn35_prepare_bandwidth`, `dcn35_optimize_bandwidth`, `dcn35_disable_plane`, cursor offload hooks, block-gating calculators, and `hardware_release`; private funcs add `dcn35_init_pipes`, root-clock controls, `enable_plane`, and DP divider policy.
- Dependencies/integration: still reuses `dcn32_set_input_transfer_func`, `dcn32_set_output_transfer_func`, `dcn32_calculate_dccg_k1_k2_values`, and `dcn32_dsc_pg_status`, showing DCN3.5 is evolutionary rather than a clean rewrite.
- Risks/study notes: differences from `dcn351_init.c` are subtle but meaningful, especially `disable_link_output = dcn35_disable_link_output` and `resync_fifo_dccg_dio = dcn314_resync_fifo_dccg_dio`; generation mix-ups here would change low-level bring-up behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.h`
- Purpose: constructor declaration for binding the DCN3.5 sequencer.
- Important symbols/configuration: `dcn35_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration: intended for the resource/ASIC construction path.
- Risks/study notes: the name uses “construct” rather than “init_functions”, matching the newer generation’s naming style.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/Makefile`
- Purpose: build manifest for the DCN3.5.1 sequencer objects.
- Important symbols/configuration: `DCN351 = dcn351_hwseq.o dcn351_init.o`; those objects are appended to `AMD_DISPLAY_FILES` through `AMD_DAL_DCN351`.
- Dependencies/integration: ties the generation-specific implementation into the larger AMD display build using `$(AMDDALPATH)` path expansion.
- Risks/study notes: the prefix path here is `$(AMDDALPATH)/dc/dcn351/` while the manifest location is under `dc/hwss/dcn351/`; this may be correct via upstream make layout, but it is a path convention worth confirming when debugging build inclusion.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.c`
- Purpose: small DCN3.5.1 override layer that adjusts PG decision propagation and the exact ONO power-up/power-down ordering on top of DCN3.5 behavior.
- Important symbols/configuration: `dcn351_calc_blocks_to_gate/ungate()` call the DCN3.5 calculators and then force lower HUBP/DPP instances to follow the highest active one; `dcn351_hw_block_power_up/down()` interleave HUBP/DPP and DSC sequencing in a fixed pipe-order pass.
- Dependencies/integration: directly depends on `dcn35_calc_blocks_to_gate/ungate()` and `pg_cntl` function pointers; no new feature domains are introduced, only sequencing changes.
- Risks/study notes: this file is effectively a policy patch over DCN3.5 PG ordering; if display power issues differ between 3.5 and 3.5.1, this is the first place to compare because the behavior changes are narrow but high impact.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.h`
- Purpose: prototype header for the DCN3.5.1 power-sequencing overrides.
- Important symbols/configuration: declares only the four override functions: gate/ungate calculation and HW block power up/down.
- Dependencies/integration: includes `hw_sequencer_private.h` for `struct dc`, `struct dc_state`, and `struct pg_block_update`.
- Risks/study notes: narrow API surface matches the implementation’s role as a delta over DCN3.5 rather than a full sequencer fork.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.c`
- Purpose: constructs the DCN3.5.1 function tables by reusing most DCN3.5 behavior but swapping in 3.5.1-specific power-gating order logic.
- Important symbols/configuration: `dcn351_funcs` mainly mirrors `dcn35_funcs` but uses `dcn351_calc_blocks_to_gate/ungate` and `dcn351_hw_block_power_up/down`; private funcs mostly mirror DCN3.5.
- Dependencies/integration: continues to rely on many DCN3.2/DCN3.5 helpers, e.g. `dcn32_unblank_stream`, `dcn32_set_*_transfer_func`, `dcn35_prepare_bandwidth`, and `dcn35_root_clock_control`.
- Risks/study notes: unlike `dcn35_init.c`, this table uses `disable_link_output = dcn32_disable_link_output` and omits the `resync_fifo_dccg_dio` private hook, so 3.5.1 is not a pure superset of 3.5; those differences are worth validating against intended ASIC behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.h`
- Purpose: constructor declaration for the DCN3.5.1 sequencer.
- Important symbols/configuration: `dcn351_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration: called by generation selection code during device/resource initialization.
- Risks/study notes: header is intentionally minimal; the interesting part is the function-table composition in `dcn351_init.c`, not this declaration itself.

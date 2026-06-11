# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.c`
- Purpose: major DCN3.0 implementation file covering color pipeline programming, writeback, init, infoframes/AVMUTE/DMData, MALL idle-power optimization, bandwidth prep, pending-update waits, and underflow debug capture.
- Important symbols: `dcn30_log_color_state()` dumps DPP and MPC color state/capabilities. `dcn30_set_blend_lut`, `dcn30_set_input_transfer_func`, `dcn30_program_gamut_remap`, and `dcn30_set_output_transfer_func()` program DPP/MPC LUTs, 3D LUT, shaper, and gamut matrices.
- Important symbols: writeback pipeline is managed by `dcn30_set_writeback()`, `dcn30_update_writeback()`, `dcn30_enable_writeback()`, `dcn30_disable_writeback()`, `dcn30_program_all_writeback_pipes_in_tree()`, plus `dcn30_mmhubbub_warmup()` for VM buffer warmup.
- Important symbols: `dcn30_init_hw()` is the DCN3.0 bring-up path and adds link-active/FEC detection, seamless-boot-aware pipe init, panel/ABM init, watermarks, hard max memclk, CRB init, and DMUB capability query.
- Important symbols: `dcn30_apply_idle_power_optimizations()` is a dense DMUB/MALL policy function. It handles no-memory-request optimization, MALL eligibility checks, cursor copy into cached memory, and timer derivation from refresh/stutter period.
- Dependencies/integration: broad coupling to `dccg`, `clk_mgr`, `hubbub`, `dpp`, `mpc`, `dwbc`, `mcif_wb`, `stream_enc`, `timing_generator`, `panel_cntl`, DMUB service, and link service.
- Risks: many feature gates depend on runtime capability bits and function-pointer presence. Several paths use `ASSERT`/`BREAK_TO_DEBUGGER` on mismatches. MALL enablement is eligibility- and timing-sensitive; incorrect timer calculations or stream assumptions could affect idle stability.
- Study notes: this file is the best reference in the subset for DCN3-era feature expansion beyond basic display sequencing: advanced color, writeback, DMUB collaboration, MALL, and underflow observability.

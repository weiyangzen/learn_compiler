# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.c`
- Purpose: implements DCN3.1-specific init, power-gating, backend reset, HPO control, static-screen handling, Z10 save/restore, address-space init, and DMUB backlight control.
- Important symbols: `enable_memory_low_power()` centralizes optional low-power programming for DMCU ERAM, OPTC, VGA memory, MPC memory, and VPG shutdown. `dcn31_init_hw()` extends DCN3.0 init with endpoint-type filtering, optional ODM-related eDP blanking, HPO setup, and conditional CRB init.
- Important symbols: `dcn31_dsc_pg_control`, `dcn31_enable_power_gating_plane`, and `dcn31_hubp_pg_control` provide generation-specific gating with root-clock optimization awareness. `dcn31_update_info_frame()` routes DP infoframes through HPO DP stream encoders for 128b/132b links.
- Important symbols: `dcn31_z10_save_init()` / `dcn31_z10_restore()` use DMUB idle-opt commands. `dcn31_init_sys_ctx()` converts GART base addresses when they are MC-relative. `dcn31_reset_hw_ctx_wrap()` and helper `dcn31_reset_back_end_for_pipe()` tear down backend state, blank/disable streams, handle eDP/DSC/audio/resource cleanup, and power down old clock sources when reprogramming.
- Dependencies/integration: strong coupling to `link_service`, `clock_source`, `hubbub`, `timing_generator`, `stream_enc`/HPO stream enc, `panel_cntl`, `dmub_srv`, `dmcu`, and current/new `dc_state` comparisons.
- Risks: reset logic is sequencing-sensitive and manipulates live hardware state plus `dc->current_state`. There are several workaround flags (`skip_blank_stream`, seamless/fast boot, smart mux, DDS) that complicate reasoning. Backlight path always sets ABM pipe via DMUB before issuing non-AUX backlight commands.
- Study notes: this is the most instructive file in the subset for state-transition teardown and modern link/HPO-aware reset behavior.

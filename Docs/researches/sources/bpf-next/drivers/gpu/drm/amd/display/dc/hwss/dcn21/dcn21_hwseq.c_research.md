# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.c`
- Purpose: adds DCN2.1-specific power-management, address-space initialization, ABM/DMUB backlight control, and a platform workaround.
- Important symbols: `dcn21_init_sys_ctx()` fills `dcn_hubbub_phys_addr_config` from `dc_phy_addr_space_config` and refreshes MMHUB page-table base from registers; `dcn21_s0i3_golden_init_wa()` gates a Renoir workaround on DCCG state.
- Important symbols: `dcn21_optimize_pwr_state()` / `dcn21_exit_optimized_pwr_state()` are thin wrappers around `clk_mgr->update_clocks()`. `dcn21_PLAT_58856_wa()` toggles DPMS around monitor-off HDMI hotplug to avoid PHY PLL hangs.
- Important symbols: ABM path is split between direct ABM ops and DMUB command submission: `dcn21_dmub_abm_set_pipe()`, `dmub_abm_set_backlight()`, `dcn21_set_abm_immediate_disable()`, `dcn21_set_pipe()`, `dcn21_set_backlight_level()`. `dcn21_is_abm_supported()` rejects streams participating in ODM splits.
- Dependencies/integration: uses DMUB command structures, `link_service`, `abm`, `panel_cntl`, `dmcu`, `dccg`, and `hubbub`.
- Risks/study notes: ABM behavior depends on whether `dmcu` exists and whether `abm->funcs->set_pipe_ex` is implemented. The explicit workaround functions show that power/link sequencing bugs are handled in hwseq, not only in link code.

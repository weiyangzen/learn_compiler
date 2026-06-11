# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.c`
- Purpose: DCN3.2 hardware-sequencer implementation for power gating, MALL/CAB idle optimizations, SubVP/phantom handling, DSC/ODM programming, transfer functions, link disable/unblank, and boot-time HW init.
- Important symbols/configuration: `dcn32_apply_idle_power_optimizations()` builds DMUB CAB commands; `dcn32_update_force_pstate()/update_mall_sel()/program_mall_pipe_config()` manage SubVP/FPO/MALL; `dcn32_init_hw()` is the main bring-up path; `dcn32_update_dsc_on_stream()` and `dcn32_update_odm()` coordinate DSC and ODM slices; many paths are gated by `dc->debug.*`, DMUB caps, PSR state, and `safe_to_disable`.
- Dependencies/integration: heavy use of function-pointer subsystems (`clk_mgr`, `dccg`, `hubbub`, `hubp`, `mpc`, `tg`, `link_enc`, `panel_cntl`, `dmub_srv`); calls older-gen helpers (`dcn20_prepare_bandwidth`, `dce110_*`, `dcn20_*`) and wires state through `dc_state`, `pipe_ctx`, `resource_pool`, and DMUB inbox/ringbuffer messages.
- Risks/study notes: logic is stateful and ordering-sensitive; visible review points include `dcn32_subvp_pipe_control_lock()` reusing `pipe_mall_type` inside an unlock loop without recomputation, `dcn32_update_mall_sel()` keeping `cache_cursor` sticky across pipes, and multiple “wait/disable/re-enable” sequences where mismatched current/new context could cause hard-to-debug display hangs or phantom-pipe regressions.

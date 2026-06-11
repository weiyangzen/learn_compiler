# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.c`
- Purpose: setup and runtime control for panel replay, covering both VESA Panel Replay and AMD FreeSync Replay paths.
- Important symbols: `dp_setup_replay()` selects replay flavor; `dp_setup_panel_replay()` programs DPCD replay/alpm/frame-skip registers and copies settings into DMUB; `dp_pr_enable()`, `dp_pr_copy_settings()`, `dp_pr_update_state()`, `dp_pr_set_general_cmd()`, and `dp_pr_get_state()` are DMUB-facing control/query helpers.
- Dependencies: eDP panel control, DPCD/DM helper access, DMUB service, and `dmub_replay` command structures; also scans `dc->current_state->res_ctx.pipe_ctx[]` to derive stream/timing instances.
- Integration role: turns capability data already stored on `link->dpcd_caps` and `link->replay_settings.config` into sink DPCD programming plus DMUB configuration for runtime replay control.
- Risks/study notes: only DP SST is supported in visible code; many behaviors depend on finding exactly one matching pipe context; `dp_pr_get_state()` busy-retries up to 1000 GPINT reads and asserts on failure.

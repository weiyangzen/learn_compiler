# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.c

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.c`
Purpose: implementation of the DC-side DMUB/DMCUB service wrapper. It handles command submission, power/idle transitions, diagnostics, FAMS/SubVP programming, cursor updates/offload, IPS residency, and LSDMA command packaging.

Important symbols/configuration:
- Construction/lifecycle:
  - `dc_dmub_srv_create()`, `dc_dmub_srv_destroy()`, `dc_dmub_srv_construct()`.
  - Failure path centralizes through `dc_dmub_srv_handle_failure()` -> diagnostic logging + optional `dm_helpers_dmu_timeout()`.
- Command transport:
  - Two command paths based on `dmub->inbox_type`: register interface (`dc_dmub_srv_reg_cmd_list_queue_execute`) and frame-buffer/ring-buffer interface (`dc_dmub_srv_fb_cmd_list_queue_execute`).
  - `dc_dmub_srv_wait_for_idle()`, `dc_dmub_srv_cmd_run[_list]()`, `dc_wake_and_execute_dmub_cmd[_list]()`, and `dc_wake_and_execute_gpint()` wrap submission with idle-exit/re-entry handling.
- Idle/power integration:
  - `dc_dmub_srv_apply_idle_power_optimizations()`, `dc_dmub_srv_notify_idle()`, `dc_dmub_srv_exit_low_power_state()`, `dc_dmub_srv_is_hw_pwr_up()`, `dc_dmub_srv_set_power_state()`, `dc_dmub_srv_notify_fw_dc_power_state()`.
  - Behavior is heavily driven by `dc->config.disable_ips*`, `dc->debug.disable_timeout`, `dc->debug.optimize_ips_handshake`, and shared DMUB IPS state.
- FAMS/SubVP:
  - `dc_dmub_srv_p_state_delegate()` packages FAMS setup based on `stream_status->fpo_in_use`.
  - `dc_dmub_setup_subvp_dmub_command()` plus helper population functions encode SubVP/VBLANK/DRR scheduling data for firmware.
  - `dc_dmub_srv_fams2_update_config()`, `dc_dmub_srv_fams2_drr_update()`, `dc_dmub_srv_fams2_passthrough_flip()` support newer FAMS2 programming and fast-flip passthrough.
- Cursor handling:
  - `dc_send_update_cursor_info_to_dmu()` sends a two-command cursor payload when PSR/Replay or panel conditions warrant it.
  - Cursor offload: `dc_dmub_srv_cursor_offload_init()`, `dc_dmub_srv_control_cursor_offload()`, `dc_dmub_srv_program_cursor_now()`.
- Diagnostics/utilities:
  - `dc_dmub_srv_log_diagnostic_data()` dumps DMUB debug state.
  - `dc_dmub_srv_query_caps_cmd()`, `dc_dmub_srv_get_visual_confirm_color_cmd()`, `dc_dmub_srv_enable_dpia_trace()`, boot-time CRC init, pre-OS logging.
  - LSDMA wrappers package various copy/fill/register-write commands.

Dependencies:
- DC core/private internals: `dc.h`, `core_types.h`, `dc_state_priv.h`, `dc_plane_priv.h`, `resource.h`, `clk_mgr.h`.
- DMUB service layer: `../dmub/dmub_srv.h`, command unions/types from DMUB headers.
- Helper/math code: `conversion.h`, `dm_helpers.h`.
- This file relies on many opaque helpers declared elsewhere such as `resource_is_pipe_type`, `dc_state_get_stream_status`, `dc_state_get_paired_subvp_stream`, `dm_execute_dmub_cmd[_list]`.

Integration role:
- This is the operational bridge between DC software state and DMCUB firmware.
- It is not just transport; it embeds policy for power-state sequencing, scheduling metadata, timeout recovery, and feature enablement.
- Plane/stream data from `dc.h` feed directly into firmware command payloads here.

Risks:
- Idle transition logic is stateful and concurrency-sensitive (`idle_allowed`, `idle_exit_counter`, `needs_idle_wake`). Re-entrancy bugs would be hard to diagnose.
- Many waits spin or retry indefinitely when `debug.disable_timeout` is set.
- Firmware command construction assumes exact DMUB struct layouts and semantic contracts; mismatches are effectively ABI bugs.
- Some helper math is delicate: SubVP/DRR timing conversions, scale-factor reduction, watermark conversion, and line-time computations are easy places for off-by-one errors.
- `dc_dmub_srv_get_pipes_for_stream()` overwrites `pipes` with `i` instead of building a bitmask; if intended as a mask, that would be suspect from the shown code.

Study notes:
- Read this file as three layers: transport wrappers, power/idle coordination, then feature-specific payload builders.
- The most important dependency from `dc_surface.c` is `dc_plane_get_pipe_mask()`, used in FAMS2 passthrough flip packaging.
- This file contains many DCN-generation conditionals in behavioral form rather than preprocessor form; trace through `dc->caps`, `dc->config`, and `dc->debug`.

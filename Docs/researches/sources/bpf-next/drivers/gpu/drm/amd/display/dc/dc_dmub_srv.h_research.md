# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.h

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.h`
Purpose: public header for the DC-side DMUB service wrapper and its auxiliary command parameter structs.

Important symbols/configuration:
- `struct dc_reg_helper_state`: tracks batched register-helper offload state (`gather_in_progress`, repeated address detection, pending `dmub_rb_cmd`, register sequence count).
- `struct dc_dmub_srv`: owns `struct dmub_srv *`, DC context pointer, register-helper state, idle tracking (`idle_exit_counter`, `idle_allowed`, `needs_idle_wake`), cached IPS driver signals, and cursor-offload enablement.
- Declares the main service APIs:
  - command execution/wrappers: `dc_dmub_srv_cmd_run[_list]`, `dc_wake_and_execute_dmub_cmd[_list]`, `dc_wake_and_execute_gpint`
  - idle/power: `dc_dmub_srv_apply_idle_power_optimizations`, `dc_dmub_srv_set_power_state`, `dc_dmub_srv_notify_fw_dc_power_state`, `dc_dmub_srv_should_detect`
  - feature hooks: SubVP/FAMS2, cursor updates/offload, IPS residency, LSDMA, boot CRC, hardware release, pre-OS info logging.
- ABI-like payload helper structs for LSDMA:
  - `lsdma_linear_sub_window_copy_params`
  - `lsdma_send_tiled_to_tiled_copy_command_params`
- `struct ips_residency_info` documents returned residency statistics layout.

Dependencies:
- `dm_services_types.h`, `dmub/dmub_srv.h`, plus forward declarations for `dc`, `pipe_ctx`, `dc_state`, `dc_surface_update`.

Integration role:
- This header is the local interface consumed by the rest of DC when it needs firmware command submission or DMUB-managed features.
- It complements `dc.h`: `dc.h` exposes a few DMUB-related high-level DC APIs, while this file exposes the service implementation surface directly.

Risks:
- The header exposes a lot of firmware-specific operational detail, which increases coupling between unrelated DC subsystems and DMUB command formats.
- Bitfield-heavy LSDMA parameter structs are layout-sensitive; callers must match firmware expectations exactly.

Study notes:
- Use this header as the map for `dc_dmub_srv.c`: most exported functions correspond to distinct firmware feature families.
- The documented comments around wake/idle wrappers are important; they define intended call discipline when DMCUB may be asleep.

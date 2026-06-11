# Research: sources/bpf-next/drivers/ps3/ps3-sys-manager.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/ps3/ps3-sys-manager.c`
Purpose: PS3 system-manager protocol driver over VUART port 2, handling power/reset/thermal notifications and final shutdown/restart handshakes with the hypervisor-side policy manager. Important symbols: protocol enums and packed payload helpers, `ps3_sys_manager_send_attr()`, `ps3_sys_manager_send_next_op()`, `ps3_sys_manager_handle_msg()/handle_event()/handle_cmd()`, and final restart/poweroff routines.

Dependencies/integration: built atop `ps3-vuart` async reads/writes, registers platform restart/poweroff ops via `ps3_sys_manager_register_ops()`, and uses `kill_cad_pid(SIGINT, 1)` to surface button presses into generic Linux shutdown flow. Risks/study notes: protocol parsing assumes only 24- or 32-byte messages; several paths `BUG_ON` read failures instead of recovering; final poweroff/restart loops never return and rely on synchronous polling after async reads are canceled.

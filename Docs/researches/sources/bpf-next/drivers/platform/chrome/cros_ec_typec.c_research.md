# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_typec.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_typec.c`
- Purpose: Type-C/USB-PD control driver layered on top of the EC, integrating Linux Type-C, mux, retimer, partner, cable, and altmode frameworks.
- Important symbols: `cros_typec_get_cmd_version()` probes `EC_CMD_USB_PD_CONTROL` version; `cros_typec_init_ports()` parses child fwnodes and registers Type-C ports; `cros_typec_port_update()` reads PD control state then updates mux/orientation/roles/partner lifecycle; `cros_typec_handle_status()` consumes `EC_CMD_TYPEC_STATUS` events including SOP/SOP' discovery, hard reset, VDM reply, and attention; `cros_typec_enable_dp()`, `_enable_tbt()`, and `_enable_usb4()` translate EC mux/PD state into Type-C framework state.
- Dependencies/configuration: heavy dependencies on the Type-C core, mux/retimer/role-switch handles, USB PD identity/capability helpers, ChromeOS EC feature bits, and auxiliary headers `cros_typec_vdm.h` / `cros_typec_altmode.h`.
- Integration role: converts EC-managed PD state into Linux’s structured Type-C model, including partner/cable registration, altmode registration, and role-swap operations routed back through EC commands.
- Risks: large state machine spread across EC status queries, mux-info reads, and discovery handling; some operations depend on minimum `pd_ctrl_ver`; altmode/cable VDO synthesis is partly heuristic because it reconstructs data from EC responses rather than receiving framework-native objects directly; partner/cable cleanup must stay balanced across disconnect/hard-reset paths.
- Study notes: understand three layers separately: port enumeration from firmware nodes, steady-state port updates from `EC_CMD_USB_PD_CONTROL`, and asynchronous discovery/event handling from `EC_CMD_TYPEC_STATUS`. `needs_mux_ack` adds an EC-specific acknowledgement path after mux configuration.

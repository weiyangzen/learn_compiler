# Research: sources/bpf-next/drivers/platform/chrome/cros_typec_switch.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_typec_switch.c`
- Purpose: controls Type-C muxes and retimers managed by the ChromeOS EC using Linux `typec_mux` and `typec_retimer` frameworks.
- Important symbols: `cros_typec_configure_mux()` maps Linux mux state to EC mux flags, clears/set-done events, sends `TYPEC_CONTROL_COMMAND_USB_MUX_SET`, then polls `EC_CMD_TYPEC_STATUS` up to 1s; `cros_typec_register_switches()` enumerates ACPI child nodes and registers per-port switch/retimer devices.
- Dependencies/config: ACPI child `_ADR` numbering, Chrome EC host commands, Type-C mux/retimer APIs.
- Integration role: platform child of the EC that exposes per-port mux primitives to the USB Type-C stack, translating abstract mode states to EC event-driven completion.
- Risks: polling loop is synchronous and can sleep up to 1s; port storage is fixed at `EC_USB_PD_MAX_PORTS`; error cleanup unregisters all already-registered switches; mode mapping only handles safe/USB/DP explicitly.
- Study notes: child node properties `mode-switch` and `retimer-switch` drive what gets registered, and EC event bits `PD_STATUS_EVENT_MUX_{0,1}_SET_DONE` are central to completion.

# Research: sources/bpf-next/drivers/usb/typec/mux.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/mux.c`
- Purpose: core support for Type-C orientation switches and mode muxes, including device registration and graph/fwnode-based aggregation of multiple underlying switch/mux devices.
- Important symbols/configuration: `fwnode_typec_switch_get()` and `fwnode_typec_mux_get()` search firmware graph connections tagged with `orientation-switch` or `mode-switch`; `typec_switch_set()` and `typec_mux_set()` fan out state updates across up to `TYPEC_MUX_MAX_DEVS` devices. Registration APIs are `typec_switch_register()` and `typec_mux_register()`.
- Dependencies/integration: depends on the `typec_mux_class` class, firmware graph matching, module refcounting for provider drivers, and the Type-C class calling these helpers from port/altmode logic.
- Risks: aggregation capacity is fixed at 3 devices. Partial programming failures stop on the first hard error, so multi-device topologies can be left partly updated. Discovery returns `-EPROBE_DEFER` if any linked provider exists in firmware but is not yet registered.
- Study notes: this file is the generic plumbing used by most concrete mux/retimer drivers in `drivers/usb/typec/mux/`.

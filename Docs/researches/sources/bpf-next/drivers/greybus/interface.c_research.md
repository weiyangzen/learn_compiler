# Research: sources/bpf-next/drivers/greybus/interface.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/interface.c`
- Purpose: manages interface activation, DME probing, power control, mode switching, manifest-driven enumeration, runtime PM, and interface sysfs.
- Important symbols/config: timeouts/autosuspend constants; Toshiba DME attribute IDs; interface sysfs attrs (`vendor_id`, `product_id`, `serial_number`, `power_state`, `interface_type`, power samples); `gb_interface_activate()/deactivate()/enable()/disable()/request_mode_switch()`.
- Dependencies: SVC control/power/DME operations, control-connection helpers, manifest parser, bundle creation/add/destroy, runtime PM, workqueues/completions.
- Integration role: this is the per-interface state machine between hotplugged modules and the bundle/control devices exposed on the Greybus bus.
- Risks: DME discovery is explicitly Toshiba-centric and rejects unknown manufacturers; several behavior switches are quirk-based (`NO_GMP_IDS`, `NO_INIT_STATUS`, `LEGACY_MODE_SWITCH`, `NO_PM`, etc.); enable path tolerates partial bundle registration by destroying failed bundles and continuing; suspend/resume ordering depends on control, hibernate, and refclk transitions succeeding in sequence.
- Study notes: `active` and `enabled` are separate phases. Activation powers/links/routes the interface; enablement opens the control connection, fetches/parses the manifest, registers bundles, and enables runtime PM.

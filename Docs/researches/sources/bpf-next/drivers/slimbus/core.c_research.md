# Research: sources/bpf-next/drivers/slimbus/core.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/slimbus/core.c`
- Purpose: SLIMbus bus core implementing bus/device/driver registration, device matching, device enumeration from DT or runtime report-present events, logical-address management, and device status transitions.
- Key symbols/config: `slimbus_bus`, `__slim_driver_register()`, `slim_register_controller()`, `slim_unregister_controller()`, `slim_get_device()`, `slim_device_report_present()`, `slim_get_logical_addr()`, and `slim_report_absent()`.
- Dependencies/integration: ties `struct slim_controller`, `struct slim_device`, DT child parsing, runtime PM around report-present, logical-address allocation via `ida`, and transaction state from the controller.
- Risks: controller registration only sets up framework state and child devices, not a Linux `device` for the controller itself; logical-address ownership depends on whether the controller supplies `get_laddr`/`set_laddr`; error paths often convert failures to `-EPROBE_DEFER`.
- Study notes: there are two discovery models: static OF child registration and dynamic runtime enumeration via `REPORT_PRESENT`.

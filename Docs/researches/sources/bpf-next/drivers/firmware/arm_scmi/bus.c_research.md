# Research: sources/bpf-next/drivers/firmware/arm_scmi/bus.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/bus.c`
- Purpose: SCMI protocol bus layer plus dynamic SCMI device request/create/destroy infrastructure used by SCMI protocol drivers and core enumeration.
- Important symbols/config: `scmi_bus_type`; global requested-device registry (`scmi_requested_devices`, notifier head `scmi_requested_devices_nh`); `scmi_protocol_device_request/unrequest`; device lifecycle helpers `scmi_device_create`, `scmi_device_destroy`, `__scmi_device_create/destroy`; uniqueness guard `scmi_syspower_registered`.
- Dependencies/integration: ties SCMI drivers to discovered protocol instances, exposes sysfs attributes (`protocol_id`, `name`, `modalias`), and coordinates with raw mode config through `CONFIG_ARM_SCMI_RAW_MODE_SUPPORT`.
- Risks: duplicate request prevention and device creation race avoidance are central; system-power protocol is globally singleton by atomic guard; deferred probing happens if `scmi_dev->handle` is absent.
- Study notes: the key design is two-stage: drivers request protocol/name pairs globally, then each SCMI instance creates matching child devices later. This file is the dynamic bus-management backbone, not a transport implementation.

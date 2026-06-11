# Research: sources/bpf-next/drivers/base/auxiliary.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/auxiliary.c`
Purpose: implementation of the auxiliary bus, including matching, uevents, probe/remove/shutdown plumbing, and helper APIs for creating/registering auxiliary devices and drivers. Important symbols are `auxiliary_bus_type`, `auxiliary_match_id()`, `auxiliary_device_init()`, `__auxiliary_device_add()`, `__auxiliary_driver_register()`, `auxiliary_device_create/destroy()`.

Dependencies/integration: gated by `CONFIG_AUXILIARY_BUS`, this provides the bus-level contract used by subsystems that split a parent device into logical child devices without a physical bus binding. Risks/study notes: device/driver names encode `modname.name.id` and matching intentionally ignores the trailing numeric instance; lifetime rules are strict because init/add and delete/uninit are separate phases.

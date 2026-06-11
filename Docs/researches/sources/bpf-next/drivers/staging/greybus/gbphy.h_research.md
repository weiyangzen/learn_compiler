# Research: sources/bpf-next/drivers/staging/greybus/gbphy.h

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/gbphy.h`
- Purpose: type definitions and helper API for gbphy bus devices/drivers.
- Important symbols: `struct gbphy_device`, `struct gbphy_device_id`, `struct gbphy_driver`, registration macros `module_gbphy_driver`, `gb_gbphy_register`, and runtime-PM helper inlines.
- Dependencies/integration: wraps generic Linux `device_driver` with Greybus-specific match key `protocol_id`; runtime PM helpers delegate to `pm_runtime_*`.
- Risks: `gbphy_runtime_get_sync()` converts PM errors into logged failures plus `pm_runtime_put_noidle()`, so callers should not double-compensate.
- Study notes: the header explains expected probe contract for gbphy client drivers better than the implementations do.

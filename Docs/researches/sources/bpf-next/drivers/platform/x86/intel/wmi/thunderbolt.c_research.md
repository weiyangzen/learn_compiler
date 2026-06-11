# Research: sources/bpf-next/drivers/platform/x86/intel/wmi/thunderbolt.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/wmi/thunderbolt.c`
Purpose: minimal WMI driver exposing a write-only sysfs control to force Thunderbolt controller power. Important symbols: GUID `86CCFD48-205E-4A77-9C48-2021CBEDE341`, `force_power_store()`, and WMI procedure invocation with mode `0` or `1`. Dependencies/integration: uses `wmidev_invoke_procedure()` rather than WMI blocks, publishes only the `force_power` sysfs attribute, and depends on platform firmware interpreting procedure instance `0`, method `1`. Risks/study notes: input parsing only inspects `buf[0]` through `hex_to_bin()`, so accepted syntax is intentionally narrow; there is no readback path, so state must be inferred externally.

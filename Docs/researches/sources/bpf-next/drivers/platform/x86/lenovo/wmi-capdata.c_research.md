# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.c`
- Purpose: Caches Lenovo “Capability Data” WMI blocks and exposes them to sibling drivers through the component framework and exported lookup helpers.
- Important symbols: GUIDs for `LENOVO_CAPABILITY_DATA_00`, `01`, and `FAN_TEST_DATA`; `struct cd_list`; `struct lwmi_cd_priv`; `lwmi_cd_match_add_all()`, `lwmi_cd00_get_data()`, `lwmi_cd01_get_data()`, `lwmi_cd_fan_get_data()`.
- Dependencies/integration: Central dependency for `lenovo-wmi-other`; also depends on ACPI notifier updates, WMI block queries, and component master/component relationships, including a nested “sub-master” flow for fan test data.
- Behavior details: `lwmi_cd_setup()` allocates a typed flex-array cache, then `lwmi_cd_cache()` populates it from `wmidev_block_query()`. `capdata01` registers an ACPI notifier and refreshes cache on `ACPI_AC_NOTIFY_STATUS`. `capdata00` may act as sub-master and optionally bind `FAN_TEST_DATA`.
- Risks: `cd_list->count` is `u8`, so very large instance counts would truncate after allocation. `lwmi_cd_cache()` silently skips malformed blocks instead of failing the device. Sub-master callback sequencing is subtle and intentionally defensive against reprobe/rebind edge cases.
- Study notes: This file is mostly infrastructure glue; the real exported contract is “typed cached lists plus component binding,” not direct sysfs or input functionality.

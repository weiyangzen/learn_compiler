# Research: sources/bpf-next/include/linux/power_supply.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power_supply.h`
Core power-supply subsystem interface and data model. It defines status/type/property enums, `power_supply_desc`, `power_supply`, registration/query APIs, notifier hooks, supplier/supplicant relationships, extension mechanism, and the rich `power_supply_battery_info` structure for charger and capacity modeling. Dependencies span device model, workqueues, LEDs, thermal, sysfs, and notifier infrastructure; integration is broad across chargers, batteries, USB/PD power sources, thermal zones, and userspace sysfs/uevent ABI. Study risks are enum/property unit conventions, config-dependent APIs, the distinction between class callbacks and helper wrappers, and the large static battery-info schema whose fields encode charging and capacity algorithms rather than just metadata.

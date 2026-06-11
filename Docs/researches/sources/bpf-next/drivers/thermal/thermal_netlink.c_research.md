# Research: sources/bpf-next/drivers/thermal/thermal_netlink.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_netlink.c`
- Purpose: generic-netlink control and notification plane for the thermal subsystem.
- Important symbols: `thermal_genl_family`, multicast groups, `thermal_genl_sampling_temp()`, event encoders like `thermal_notify_tz_*()` / `thermal_notify_cdev_*()`, command handlers for zone/cdev enumeration and user thresholds.
- Dependencies: generic netlink, public UAPI `<uapi/linux/thermal.h>`, thermal core iteration APIs, threshold helpers, capability checks for mutating commands.
- Integration role: emits sampling and event multicasts, exposes commands to query thermal zones/trips/temps/governors/cooling devices, and lets privileged users add/delete/flush per-zone user thresholds.
- Risks: event payload construction is repetitive and easy to desynchronize with UAPI attributes; some commands return `-EINVAL` for missing IDs/not found rather than more precise errors; threshold mutations are admin-only but otherwise directly affect runtime zone behavior.
- Study notes: this file makes the thermal core externally observable without sysfs polling; the split between sampling and event multicast groups is worth noting.

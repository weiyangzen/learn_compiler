# Research: sources/bpf-next/drivers/thermal/thermal_netlink.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_netlink.h`
- Purpose: internal declarations for thermal netlink features and stubs when `CONFIG_THERMAL_NETLINK` is disabled.
- Important symbols: `struct thermal_genl_cpu_caps`, multicast-group enum, notifier event constants, notification/helper prototypes.
- Dependencies: notifier support and thermal forward declarations.
- Integration role: shared contract between the core and netlink implementation; lets the rest of the subsystem call notification hooks unconditionally.
- Risks: disabled builds drop all notifications silently via inline stubs.
- Study notes: together with the UAPI header, this defines the user-visible event/control surface.

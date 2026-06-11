# Research: sources/bpf-next/include/uapi/linux/thermal.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/thermal.h`
Purpose: generic-netlink userspace ABI for thermal zones, cooling devices, trips, CPU capability, and thresholds. Important symbols: basic enums for device mode/trip type, family/group names, large attr/event/cmd enums, and direction flags `THERMAL_THRESHOLD_WAY_*`. Integration role: userspace monitors and queries thermal topology/state via netlink multicast and commands. Risks/study: event/attribute sets are extensible and largely ID-based; threshold notifications add another layer of state beyond classic trip points.

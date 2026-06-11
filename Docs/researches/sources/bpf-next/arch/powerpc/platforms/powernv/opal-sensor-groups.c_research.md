# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor-groups.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor-groups.c`
- Purpose: exposes OPAL sensor-group operations and exports `sensor_group_enable()` for other kernel users.
- Important symbols/config: `sensor_group_enable()`, `sg_store()`, `ops_info[]` currently containing only `OPAL_SENSOR_GROUP_CLEAR`, `struct sensor_group`, `struct sg_attr`.
- Dependencies: OPAL async completion APIs, sysfs groups, DT `"ibm,opal-sensor-group"` children with `ops`, `sensor-group-id`, optional `ibm,chip-id`.
- Integration role: builds `/sys/firmware/opal/sensor_groups/<group>/clear` style controls from DT-declared capabilities.
- Risks: current userspace interface only accepts writing `1` to clear; partial init cleanup mirrors other OPAL sysfs code and may leak created sysfs groups on mid-loop failure.
- Study notes: attribute set is data-driven from firmware op codes, but only a single operation is implemented in `ops_info[]` here.

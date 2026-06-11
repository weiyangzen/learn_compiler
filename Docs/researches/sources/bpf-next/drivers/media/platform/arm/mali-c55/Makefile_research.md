# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/Makefile

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/Makefile`
Build manifest for the Mali-C55 driver. It aggregates capture/core/isp/params/resizer/stats/tpg objects into `mali-c55.o` and ties the result to `CONFIG_VIDEO_MALI_C55`. Integration role is straightforward object composition. Study note: all major functional blocks are split cleanly by pipeline role.

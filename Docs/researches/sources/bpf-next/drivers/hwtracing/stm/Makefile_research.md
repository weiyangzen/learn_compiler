# Research: sources/bpf-next/drivers/hwtracing/stm/Makefile

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/Makefile`
- Build rules for STM core, protocol drivers, dummy device, and source modules.
- Important mapping: `stm_core.o` from `core.o policy.o`; separate objects for `p_basic`, `p_sys-t`, console/heartbeat/ftrace, and dummy device.
- Study note: clarifies module boundaries in the STM subsystem.

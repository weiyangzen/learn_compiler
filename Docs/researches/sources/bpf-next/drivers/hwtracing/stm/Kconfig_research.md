# Research: sources/bpf-next/drivers/hwtracing/stm/Kconfig

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/Kconfig`
- Kconfig menu for generic STM infrastructure, framing protocols, dummy device, and source drivers.
- Important configuration: `CONFIG_STM` selects `CONFIGFS_FS`; optional modules include `STM_PROTO_BASIC`, `STM_PROTO_SYS_T`, `STM_DUMMY`, `STM_SOURCE_CONSOLE`, `STM_SOURCE_HEARTBEAT`, `STM_SOURCE_FTRACE`.
- Integration role: establishes the generic trace-source/device ecosystem used by Intel STH and standalone test sources.

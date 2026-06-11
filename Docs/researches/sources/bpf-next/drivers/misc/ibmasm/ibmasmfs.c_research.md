# Research: sources/bpf-next/drivers/misc/ibmasm/ibmasmfs.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/ibmasmfs.c`
- Purpose: custom `ibmasmfs` pseudo-filesystem exposing per-service-processor command, event, reverse-heartbeat, and remote-video control files.
- Important symbols/configuration: filesystem registration via `fs_context`; `ibmasmfs_add_sp()` appends detected processors; file ops implement synchronous command execution (`command_file_*`), event wait/cancel (`event_file_*`), reverse heartbeat control, and remote display setting register access.
- Dependencies/integration: sits directly on top of `struct service_processor` and the command/event/reverse-heartbeat APIs. It also accesses MMIO remote-video registers via pointers from `remote.h`.
- Risks/study notes: the mounted view is populated from a global linked list of service processors; there is no obvious list removal in visible code, so teardown ordering matters. Remote settings writes use `simple_strtoul()` on arbitrary userspace strings and write directly to MMIO.

# Research: sources/bpf-next/include/uapi/linux/um_timetravel.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/um_timetravel.h`
ABI for User-Mode Linux “time travel” scheduling, both message-based and shared-memory-based. Key parts are `struct um_timetravel_msg`, op enums (`UM_TIMETRAVEL_*`), shared-memory capability/flag enums, `union um_timetravel_schedshm_client`, and `struct um_timetravel_schedshm` with a 4K header plus flexible client array. It depends on `<linux/types.h>` and integrates a controller/calendar with UML guests using socket messages and optional shared-memory synchronization. Risks are concurrency/protocol-ordering heavy: fields have writer ownership rules in comments, versioning via `UM_TIMETRAVEL_SCHEDSHM_VERSION` matters, and shared-memory clients must honor natural alignment and controller time domain rules.

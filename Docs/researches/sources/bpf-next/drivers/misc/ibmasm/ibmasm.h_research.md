# Research: sources/bpf-next/drivers/misc/ibmasm/ibmasm.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/ibmasm.h`
- Purpose: central internal header for IBM ASM driver state, shared constants, refcount helpers, and subsystem interfaces.
- Important symbols/configuration: driver identity macros, timeout constants, `struct command`, `struct event_buffer`, `struct event_reader`, `struct reverse_heartbeat`, `struct service_processor`, and inline `command_get/put()` using `sp->lock`.
- Dependencies/integration: included by almost every IBM ASM source. It defines the object model that command/event/heartbeat/remote/fs/module layers all share.
- Risks/study notes: lifetime is lock-coupled because `command_put()` takes the command’s owning spinlock; fields like `current_command`, `event_buffer`, and `heartbeat` are cross-context shared state.

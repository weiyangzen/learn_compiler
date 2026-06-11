# Research: sources/bpf-next/block/elevator.h

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/elevator.h`
- Defines the internal scheduler contract shared by the elevator core and scheduler implementations.
- Key types: `enum elv_merge`, `struct elevator_tags`, `struct elevator_resources`, `struct elv_change_ctx`, `struct elevator_mq_ops`, `struct elevator_type`, and `struct elevator_queue`.
- Important configuration points are the function-pointer table in `elevator_mq_ops` and the scheduler identity/debug/sysfs metadata in `elevator_type`.
- Integration role: `elevator.c` consumes these definitions, while concrete schedulers must implement the mandatory ops checked at registration time (`finish_request`, `insert_requests`, `dispatch_request`).
- Risks/study notes: lifetime is split across module refs, kobject refs, and scheduler-private resources; the header is the best map for what a scheduler may hook into, but registration-time validation in `elv_register()` is what enforces minimum completeness.

# Research: sources/bpf-next/include/linux/workqueue_types.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/workqueue_types.h`
Holds the minimal type definitions shared by workqueue consumers: forward declarations, `work_func_t`, `delayed_work_timer_fn()`, and `struct work_struct` itself. Integration role is to break include dependencies for code that only needs the type layout; the only config-sensitive field is the optional `lockdep_map`.

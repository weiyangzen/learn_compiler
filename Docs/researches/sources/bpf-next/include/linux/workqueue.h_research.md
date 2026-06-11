# Research: sources/bpf-next/include/linux/workqueue.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/workqueue.h`
Primary workqueue API and most of the inline/control-plane logic. It defines data-bit encoding for `work_struct`, delayed/RCU work wrappers, workqueue attributes and affinity scopes, static/stack initializers, queueing/cancel/flush helpers, system workqueue globals, workqueue flags, and allocation/registration APIs. Dependencies include timers, lockdep, cpumasks, RCU, and `workqueue_types.h`; major study areas are the packed `work->data` bit layout, per-cpu vs unbound semantics, memory-ordering guarantees documented on `queue_work()`, and the warning machinery discouraging flushing global system workqueues.

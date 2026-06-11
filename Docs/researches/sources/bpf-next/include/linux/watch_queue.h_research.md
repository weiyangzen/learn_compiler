# Research: sources/bpf-next/include/linux/watch_queue.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/watch_queue.h`
Defines the watch_queue infrastructure for user-mappable notification delivery over pipes. Key structures are `watch_type_filter`, `watch_filter`, `watch_queue`, `watch`, and `watch_list`; important APIs include queue sizing/filtering, watch add/remove, queue init/clear, and `post_watch_notification()`, all behind `CONFIG_WATCH_QUEUE`. Dependencies include RCU, kref, pipe internals, and UAPI watch message formats; risks/study notes are lifetime complexity (`kfree_rcu`, dual object ownership) and filter-layout ABI because userspace consumes these records directly.

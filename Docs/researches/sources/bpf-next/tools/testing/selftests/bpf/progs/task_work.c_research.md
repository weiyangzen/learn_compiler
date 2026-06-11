# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_work.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_work.c`
Positive task-work scheduling test using map-resident `struct bpf_task_work`. Three programs schedule `process_work()` through hash, array, and LRU-hash map values; the callback copies a user string into the stored element, so the key integration rule is that the `tw` object must live inside the same map value passed to `bpf_task_work_schedule_*()`.

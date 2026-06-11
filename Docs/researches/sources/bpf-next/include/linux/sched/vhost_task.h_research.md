# Research: sources/bpf-next/include/linux/sched/vhost_task.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/vhost_task.h`
Purpose: API for vhost-managed kernel tasks. It exposes create/start/stop/wake operations around an opaque `struct vhost_task`.
Key symbols: `vhost_task_create()`, `vhost_task_start()`, `vhost_task_stop()`, `vhost_task_wake()`.
Integration / risks / study notes: this header reveals only the lifecycle surface; internal scheduling/worker semantics are intentionally hidden. Callback contracts are the visible integration point.

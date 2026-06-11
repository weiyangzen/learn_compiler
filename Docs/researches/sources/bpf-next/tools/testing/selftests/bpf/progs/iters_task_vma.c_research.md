# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_vma.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_vma.c`
Purpose: records VMAs of a target task using `bpf_for_each(task_vma, ...)`. It snapshots up to 1000 `(vm_start, vm_end)` pairs into `vm_ranges` and publishes the count in `vmas_seen`, guarded so collection runs once for the matching PID. Study note: this is a simple positive example of task-scoped iterator use with bounded result storage.

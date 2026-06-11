# Research: sources/bpf-next/samples/bpf/task_fd_query_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/task_fd_query_kern.c`
Minimal BPF object with one kprobe on `blk_mq_start_request` and one kretprobe on `__blk_account_io_done`, both returning 0 and exporting GPL/version metadata. Its role is likely to provide attachable probe FDs for task-fd-query-style demonstrations elsewhere, but this file itself contains no logic beyond empty hooks. Dependencies are basic tracing headers and probe symbols. Study note: the value here is the attachment metadata, not computation; risk is only symbol availability across kernels.

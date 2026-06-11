# Research: sources/bpf-next/tools/virtio/virtio-trace/trace-agent-rw.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent-rw.c`
Per-CPU read/write worker implementation using `splice()` through a pipe buffer. Important pieces are `rw_thread_info_new()`, `rw_thread_init()`, `bind_cpu()`, and `rw_thread_main()`, which reads per-CPU `trace_pipe_raw` and forwards data to virtio-serial or stdout. Study note: it is throughput-oriented and intentionally avoids copying through userspace buffers where possible.

# Research: sources/bpf-next/tools/virtio/virtio-trace/trace-agent.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/virtio-trace/trace-agent.c`
Main program for the virtio-trace guest agent. It discovers CPU count, constructs tracefs/debugfs input paths and virtio-port output paths, parses `-o`/`-s`, starts per-CPU RW threads, and runs the control loop. Risks include hard-coded filesystem paths and leaked path buffers returned by `make_path()`.

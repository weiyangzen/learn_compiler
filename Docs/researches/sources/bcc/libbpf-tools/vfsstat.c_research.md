# Research: sources/bcc/libbpf-tools/vfsstat.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/vfsstat.c`
User-space driver for periodic VFS call-rate output. It parses optional interval/count, ensures CO-RE BTF, chooses fentry or kprobe mode, relies on mmap’ed BSS (`skel->bss->stats`), and prints per-second rates by atomically zeroing counters in user space. Study note: this is one of the simplest examples of BSS-backed telemetry in the set.

# Research: sources/bcc/libbpf-tools/biosnoop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biosnoop.bpf.c`
- Purpose/role: traces block I/O latency events end-to-end, optionally including queued time and device/cgroup/min-latency filtering.
- Key points: `infobyreq` caches `{pid,comm}` per request, `start` caches insert/issue timestamps plus device, and `events` emits final `struct event`; it hooks multiple start points (`blk_account_io_start`, `block_io_start`, merge bio) plus request issue/complete. Risks/study notes: lifecycle stitching is kernel-version dependent (`LINUX_KERNEL_VERSION` gates tracepoint argument layout), and missing entry probes degrade queued-time accuracy or force placeholder values.

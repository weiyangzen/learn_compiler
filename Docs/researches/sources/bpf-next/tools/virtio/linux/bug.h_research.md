# Research: sources/bpf-next/tools/virtio/linux/bug.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/bug.h`
Userspace `BUG()`/`BUG_ON()` shim backed by `abort()` and `assert()`. It depends on `asm/bug.h`; the main study note is that failures are process-terminating, not kernel-style diagnostics.

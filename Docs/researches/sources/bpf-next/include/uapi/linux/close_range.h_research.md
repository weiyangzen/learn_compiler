# Research: sources/bpf-next/include/uapi/linux/close_range.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/close_range.h`
Purpose: exposes flag bits for the `close_range` syscall API. Important symbols: `CLOSE_RANGE_UNSHARE` and `CLOSE_RANGE_CLOEXEC`. Dependencies/integration: tiny standalone UAPI used by libc/syscall wrappers and low-level process-management code. Risks/study notes: this header only defines flags, so semantics come from syscall behavior elsewhere; bit values must remain stable because userspace may hardcode them.

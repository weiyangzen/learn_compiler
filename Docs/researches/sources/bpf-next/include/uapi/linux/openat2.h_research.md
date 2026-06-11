# Research: sources/bpf-next/include/uapi/linux/openat2.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/openat2.h`
Purpose: syscall argument ABI for `openat2(2)`. The core is `struct open_how` plus `RESOLVE_*` path-resolution flags that harden traversal behavior beyond classic `openat(2)`, with only `<linux/types.h>` as a dependency. Risks/study: the comments explicitly promise strict validation of unknown bits and mode misuse, so userspace must negotiate kernel support carefully and not assume open-style silent masking.

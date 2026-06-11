# Research: sources/bpf-next/tools/include/nolibc/poll.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/poll.h`
Purpose: `poll()` wrapper implemented via `ppoll`/`ppoll_time64`.

Important symbols/configuration: `_sys_poll`, `poll`; converts millisecond timeout to `__kernel_timespec` or `__kernel_old_timespec`.

Dependencies/integration: uses Linux poll/time structs and generic syscall layer.

Risks/study notes: timeout conversion is inline and duplicated per call. Signal-mask argument is hardcoded `NULL`.

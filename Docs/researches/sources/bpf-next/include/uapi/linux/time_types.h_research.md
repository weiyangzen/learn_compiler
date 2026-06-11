# Research: sources/bpf-next/include/uapi/linux/time_types.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/time_types.h`
Purpose: canonical kernel-exported time structure definitions, especially y2038-safe ones. Important symbols: `__kernel_timespec`, `__kernel_itimerspec`, legacy `__kernel_old_*` timeval/timespec/itimerval`, and `__kernel_sock_timeval`; depends on `<linux/types.h>`. Integration role: lower-level building block for other UAPI headers that need explicit old/new time layouts. Risks/study: comments explicitly discourage new users of legacy timeval structures.

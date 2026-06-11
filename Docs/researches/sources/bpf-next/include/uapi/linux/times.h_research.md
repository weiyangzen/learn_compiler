# Research: sources/bpf-next/include/uapi/linux/times.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/times.h`
Purpose: exports `struct tms` for the `times()` syscall. It depends on `<linux/types.h>` and contains four `__kernel_clock_t` accumulators for user/system time of the process and waited-for children. Risks/study: very small but strictly ABI-bound.

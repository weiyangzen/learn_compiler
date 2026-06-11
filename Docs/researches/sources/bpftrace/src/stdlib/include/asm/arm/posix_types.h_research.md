# Research: sources/bpftrace/src/stdlib/include/asm/arm/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/posix_types.h`
Purpose: ARM overrides select kernel typedef widths before deferring to generic POSIX types. Important symbols/configuration: `__kernel_mode_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_old_dev_t`. Dependencies: `asm-generic/posix_types.h`. Integration: keeps ARM userspace/kernel-ish typedefs ABI-aligned in the embedded include set. Risks/study notes: these overrides alter struct layouts transitively, so they are more significant than the small file size suggests.

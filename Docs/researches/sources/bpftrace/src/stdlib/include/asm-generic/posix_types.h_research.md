# Research: sources/bpftrace/src/stdlib/include/asm-generic/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm-generic/posix_types.h`
Purpose: defines generic kernel/POSIX typedefs keyed off machine word size. Important symbols: `__kernel_*` scalar types, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_fsid_t`, and time/clock-related typedefs. Dependencies: `asm/bitsperlong.h`. Integration: common type substrate for many embedded Linux headers. Risks/study notes: this header directly controls layout/signature compatibility of many structs and syscall-facing types.

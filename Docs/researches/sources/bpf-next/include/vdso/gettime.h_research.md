# Research: sources/bpf-next/include/vdso/gettime.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/gettime.h`
Purpose: prototypes for exported vDSO time syscalls/wrappers across 32-bit and 64-bit ABIs. Integration is architecture-dependent symbol export; risk is signature split between `old_timespec32` and `__kernel_timespec`.

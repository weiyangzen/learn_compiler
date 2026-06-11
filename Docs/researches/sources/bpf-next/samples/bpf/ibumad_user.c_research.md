# Research: sources/bpf-next/samples/bpf/ibumad_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/ibumad_user.c`
Userspace companion that loads `ibumad_kern.o`, attaches all contained programs, periodically dumps nonzero class counts from `read_count` and `write_count`, and prints again on SIGINT/SIGTERM. Dependencies are libbpf, getopt, and the kernel-side naming/tracepoint layout. Integration role is straight reporting, one map for reads and one for writes. Risks are limited: no sorting, no reset behavior, and it assumes all programs in the object should be attached.

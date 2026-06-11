# Research: sources/bpf-next/samples/bpf/sampleip_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sampleip_user.c`
Userspace perf sampler: loads the BPF program, opens per-CPU software perf events at a requested frequency, attaches the program to each, sleeps for the requested duration, then sorts and prints sampled IPs with kernel symbol resolution and a crude kernel-vs-user split using `_text`. Dependencies are libbpf, perf syscalls, and `trace_helpers.h`. Risks are output ordering oddity (`qsort` ascending by count), symbol-resolution dependence, and perf setup failures on restricted systems.

# Research: sources/bpf-next/samples/bpf/net_shared.h

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/net_shared.h`
Tiny shared header with basic AF/ETH/IP/TC constants and endian-conversion macros for BPF-friendly builds. It exists to decouple some samples from libc or kernel header availability. Integration role is portability glue for networking samples. Risk is duplication drift versus canonical kernel headers.

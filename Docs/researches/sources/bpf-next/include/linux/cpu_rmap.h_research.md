# Research: sources/bpf-next/include/linux/cpu_rmap.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpu_rmap.h`
Provides the reverse-map abstraction from CPU to “nearest” object/IRQ affinity target via `struct cpu_rmap`, add/update APIs, and lookup helpers. It depends on cpumasks, krefs, and slab allocation; integration is mostly IRQ steering and affinity-aware resource selection, with risks around lifetime management, fixed-size object arrays, and assuming `near[cpu].index` is valid before population.

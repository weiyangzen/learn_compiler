# Research: sources/bpf-next/arch/s390/include/asm/percpu.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/percpu.h`
s390-specific percpu access implementation using lowcore `percpu_offset`. `arch_raw_cpu_ptr()` uses `ALTERNATIVE` lowcore addressing, small-width this_cpu ops fall back to cmpxchg loops, and z196+ builds use specialized instructions (`laa`, `laag`, `lan`, `laog`, etc.) for 4/8-byte operations; cmpxchg/xchg helpers disable preemption around accesses. Integration is with lowcore, cmpxchg, and compile-time `MARCH_HAS_Z196_FEATURES`; risk is instruction-selection complexity and the assumption that preemption disable is sufficient synchronization for all local operations.

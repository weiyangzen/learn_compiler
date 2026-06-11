# Research: sources/bpf-next/arch/arc/include/asm/atomic.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/atomic.h`
Top-level ARC atomic API selector. It provides `arch_atomic_read`, includes either `atomic-llsc.h` or `atomic-spinlock.h`, and chooses generic or ARCv2-specific 64-bit atomics. This header is the integration point that hides backend differences from the rest of the kernel.

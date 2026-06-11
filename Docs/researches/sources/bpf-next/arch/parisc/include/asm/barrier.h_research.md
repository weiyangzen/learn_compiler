# Research: sources/bpf-next/arch/parisc/include/asm/barrier.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/barrier.h`
Memory-ordering layer built around `sync`, optionally patched to `nop` via `ALTERNATIVE`, plus custom acquire-load and release-store inline asm for scalar sizes. It underpins atomics and MM updates; risk is semantic: on UP many barriers collapse to compiler barriers, so callers must choose the correct generic or SMP flavor.

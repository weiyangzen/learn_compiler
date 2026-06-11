# Research: sources/bpf-next/arch/csky/include/uapi/asm/perf_regs.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/uapi/asm/perf_regs.h`
Enumerates perf register indices for `struct pt_regs`, with ABI-v2 extra registers gated by `__CSKYABIV2__`. This is the public numbering used by perf sampling APIs and `perf_regs.c`; risk is that the enum order must continue to match the in-memory register layout assumptions there.

# Research: sources/bpf-next/lib/raid/xor/s390/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/s390/xor_arch.h`
- s390 policy is simple: `arch_xor_init()` force-selects `xor_block_xc`.
- There is no benchmarking or fallback registration here; the architecture treats `xc` as the canonical best implementation.

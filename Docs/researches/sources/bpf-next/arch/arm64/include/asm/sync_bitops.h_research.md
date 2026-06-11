# Research: sources/bpf-next/arch/arm64/include/asm/sync_bitops.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/sync_bitops.h`
Purpose: always-SMP-safe bitops aliases. It maps `sync_*bit` and `arch_sync_cmpxchg` to the SMP-capable implementations even on UP kernels, mainly for Xen/external concurrency cases. Integration: semantic wrapper only; risk is assuming plain `_set_bit` safety on UP where this header says not to.

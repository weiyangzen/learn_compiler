# Research: sources/bpf-next/arch/powerpc/lib/memcmp_32.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/memcmp_32.S`
Straightforward 32-bit `memcmp` optimized for word-at-a-time comparison, with halfword and byte tails. On full-word mismatches it returns `1` or `-1` based on `cmplw`; on tail mismatches it returns the arithmetic subtraction result. That mixed return-shape still satisfies memcmp’s sign contract, but it is worth noting if callers ever assume only `{-1,0,1}`.

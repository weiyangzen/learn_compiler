# Research: sources/bpf-next/arch/powerpc/lib/memcpy_power7.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/memcpy_power7.S`
POWER7-tuned memcpy with scalar and optional VMX/stream-prefetch paths. It switches to VMX only for larger copies and when Altivec is available, then distinguishes relatively aligned and unaligned source/destination pairs using permute-based vector assembly for the latter. The file is mostly about avoiding bandwidth stalls; correctness hinges on the many alignment transitions and clean VMX enter/exit sequences.

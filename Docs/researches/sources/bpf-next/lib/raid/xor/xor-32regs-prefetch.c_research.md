# Research: sources/bpf-next/lib/raid/xor/xor-32regs-prefetch.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/xor-32regs-prefetch.c`
- Generic scalar XOR implementation using eight temporary registers plus software prefetching for destination and sources.
- `xor_32regs_p_{2..5}` handle one 8-word chunk per iteration, with the `lines = ... - 1` plus `goto once_more` structure ensuring the final prefetched chunk is processed. Risk: the control flow is subtle and only valid when the caller supplies sizes that are multiples of 8 words.

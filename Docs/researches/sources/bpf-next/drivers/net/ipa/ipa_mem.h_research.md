# Research: sources/bpf-next/drivers/net/ipa/ipa_mem.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_mem.h`
- Defines the IPA shared-memory model used by memory setup, table configuration, and QMI handshake code.
- Important symbols: `enum ipa_mem_id` enumerates all known local-memory regions, including optional/versioned stats/filter/route/NAT areas and the pseudo `IPA_MEM_END_MARKER`; `struct ipa_mem` carries `offset`, `size`, and `canary_count`; `IPA_MEM_MAX` caps temporary DMA zero buffers.
- Study notes: comments encode important invariants: offsets are post-canary, mostly 8-byte aligned, modem memory size is only 4-byte aligned, and UC event ring must be 1024-byte aligned.

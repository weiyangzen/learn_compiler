# Research: sources/bpf-next/lib/raid/xor/xor_impl.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/xor_impl.h`
- Shared internal interface for RAID5 XOR backends: defines `struct xor_block_template`, registration APIs, and the `__DO_XOR_BLOCKS` / `DO_XOR_BLOCKS` dispatch macros.
- The dispatch macro chunks `src_cnt` in groups of up to four source buffers and repeatedly applies low-level 1-4 source handlers to `dest`; this explains why backend files implement `_2`..`_5` functions even though the public API accepts arbitrary `src_cnt`.

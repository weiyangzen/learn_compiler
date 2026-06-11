# Research: sources/bpf-next/lib/raid/xor/alpha/xor.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/alpha/xor.c`
- Alpha-specific RAID5 XOR backend: defines EV5/EV6 hand-written assembly entrypoints for 2-5 source buffers, plus prefetching variants, then wraps them with `DO_XOR_BLOCKS(...)` into `xor_gen_alpha` / `xor_gen_alpha_prefetch`.
- Key integration objects are `xor_block_alpha` and `xor_block_alpha_prefetch`; dependencies are `xor_impl.h` macros and arch selection in `xor_arch.h`. The code assumes 64-byte chunking (`srl $16, 6`) and careful load/use scheduling, so correctness and performance both depend on the caller honoring alignment/size contracts from the XOR core.

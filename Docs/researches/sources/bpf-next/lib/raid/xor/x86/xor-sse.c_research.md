# Research: sources/bpf-next/lib/raid/xor/x86/xor-sse.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/x86/xor-sse.c`
- x86 SSE backend with two families: normal SSE and `pf64` variants using different prefetch patterns, each supporting 2-5 sources.
- Important symbols are the prefetch/load/store/XOR macros and `DO_XOR_BLOCKS(sse_inner, ...)` / `DO_XOR_BLOCKS(sse_pf64_inner, ...)`; wrappers use `kernel_fpu_begin/end`. Risk: all loads/stores are `movaps`, so alignment requirements are strict and implicit.

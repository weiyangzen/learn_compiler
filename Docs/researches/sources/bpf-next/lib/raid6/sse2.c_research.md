# Research: sources/bpf-next/lib/raid6/sse2.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/sse2.c`
- Purpose: SSE2 RAID-6 syndrome and XOR-syndrome implementations for x86, with x1/x2/x4 unrolled variants.
- Important symbols: `raid6_have_sse2()`, `raid6_sse21_*`, `raid6_sse22_*`, `raid6_sse24_*`; exported as `raid6_sse2x1`, `raid6_sse2x2`, and on x86_64 `raid6_sse2x4`.
- Dependencies/config: uses aligned constant table `raid6_sse_constants.x1d`; depends on `x86.h` and `<linux/raid/pq.h>`. `CONFIG_X86_64` enables the 4-way unroll.
- Integration role: more complete than SSE1 because it implements both full syndrome generation and incremental XOR updates.
- Risks: inline asm assumes 16-byte alignment and careful XMM register lifetimes; `movntdq` and `sfence` introduce cache/ordering behavior that must match intended streaming-write usage.
- Study notes: XOR paths use the standard RAID-6 optimization split into “right side” data walk plus “left side” Q-only update, avoiding full recomputation for modified ranges.

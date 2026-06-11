# Research: sources/bpf-next/tools/lib/bitmap.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/bitmap.c`
- Purpose: userspace copy of kernel bitmap helper implementations.
- Important symbols: `__bitmap_weight`, `__bitmap_or`, `bitmap_scnprintf`, `__bitmap_and`, `__bitmap_equal`, `__bitmap_intersects`, `__bitmap_set/clear`, `__bitmap_andnot`, `__bitmap_subset`, `__bitmap_xor`.
- Dependencies: `<linux/bitmap.h>` and its bit helpers/macros.
- Integration role: shared bitset operations for tools that reuse kernel bitmap APIs and formats.
- Risks: correctness depends on matching kernel bitmap macro semantics and word size; several functions assume caller-sized storage via `BITS_TO_LONGS(bits)`.
- Study notes: `bitmap_scnprintf` emits comma-separated ranges rather than raw hex, which matters for user-visible cpumask formatting.

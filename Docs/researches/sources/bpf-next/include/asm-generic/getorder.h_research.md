# Research: sources/bpf-next/include/asm-generic/getorder.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/getorder.h`
- Purpose: computes buddy-allocation order for a given size.
- Key symbols: `get_order(size)` with constant-folded path and runtime `fls`/`fls64` path.
- Dependencies/integration: depends on `PAGE_SHIFT`, `ilog2`, `fls`, `fls64`; used widely in page allocator callers.
- Risks/study notes: result is undefined for `size == 0`; compile-time zero gets a sentinel-like expression rather than hard failure.

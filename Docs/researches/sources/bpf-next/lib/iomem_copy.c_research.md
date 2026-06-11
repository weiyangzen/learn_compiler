# Research: sources/bpf-next/lib/iomem_copy.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/iomem_copy.c`
- Purpose: generic fallbacks for `memset_io`, `memcpy_fromio`, and `memcpy_toio`.
- Important symbols/config: each helper is wrapped in `#ifndef` so arches can replace it; uses `IS_ALIGNED()`, `sizeof(long)`, and `CONFIG_64BIT` to optimize aligned bulk transfers.
- Dependencies: raw I/O accessors (`__raw_readb/l/q`, `__raw_writeb/l/q`), unaligned helpers (`get_unaligned`, `put_unaligned`), type/alignment headers.
- Integration role: common byte/word copy layer for drivers touching I/O memory windows.
- Risks: uses raw accessors, so no implicit barriers or endian conversion; correctness depends on callers using it only for memory-like I/O regions.
- Study notes: bulk phase is alignment-aware, then falls back to byte copies for leading/trailing fragments.

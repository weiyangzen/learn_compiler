# Research: sources/bpf-next/lib/iomap_copy.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/iomap_copy.c`
- Purpose: simple MMIO bulk copy helpers for 32-bit and 64-bit quantities without ordering or barrier guarantees.
- Important symbols/config: `__iowrite32_copy()`, `__ioread32_copy()`, `__iowrite64_copy()`; `#ifndef __iowrite32_copy` / `#ifndef __iowrite64_copy` allow arch overrides; `CONFIG_64BIT` selects `__raw_writeq()` vs falling back to doubled 32-bit writes.
- Dependencies: `linux/io.h` raw MMIO primitives, GPL-only symbol exports.
- Integration role: used by callers that want word-sized MMIO streaming rather than per-access wrappers.
- Risks: comments explicitly state access order is not guaranteed and no post-copy barrier is issued; callers must ensure alignment and device semantics.
- Study notes: this file is intentionally tiny and architecture-neutral, providing only fallback implementations.

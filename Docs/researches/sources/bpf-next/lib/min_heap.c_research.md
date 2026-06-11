# Research: sources/bpf-next/lib/min_heap.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/min_heap.c`
- Purpose: exported out-of-line wrappers for inline min-heap helpers.
- Important symbols/configuration: symbols such as `__min_heap_init`, `__min_heap_peek`, `__min_heap_push/pop/del`, and sift/heapify wrappers all forward to `*_inline` implementations.
- Dependencies: public `<linux/min_heap.h>` definitions and callback struct.
- Integration role: provides linkable exported symbols for heap operations whose logic primarily lives in header inlines.
- Risks/study notes: behavior is defined by the inline/header implementation, not here; this file is mostly ABI/export glue.

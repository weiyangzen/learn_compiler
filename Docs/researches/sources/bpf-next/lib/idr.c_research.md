# Research: sources/bpf-next/lib/idr.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/idr.c`
- Purpose: implements both IDR (ID-to-pointer map) and IDA (ID allocator without pointer payload) on top of radix tree / XArray primitives.
- Important symbols: IDR APIs `idr_alloc_u32()`, `idr_alloc()`, `idr_alloc_cyclic()`, `idr_remove()`, `idr_find()`, `idr_for_each()`, `idr_get_next[_ul]()`, `idr_replace()`; IDA APIs `ida_alloc_range()`, `ida_find_first_range()`, `ida_free()`, `ida_destroy()`.
- Dependencies: radix tree iteration/tagging for IDR, XArray state machine (`XA_STATE`, marks, value entries) for IDA, plus caller-provided locking for IDR writers.
- Integration role: kernel-wide generic ID management layer; IDR is for pointer association, IDA is a more memory-efficient pure ID bitmap allocator.
- Risks: IDR functions assume external synchronization for modifications; several misuse paths warn or return `ERR_PTR`; IDA uses value-entry and bitmap-entry encodings, so callers must not depend on storage representation; off-by-one semantics differ (`idr_alloc()` end is exclusive, `idr_alloc_u32()` max is inclusive).
- Study notes: `idr_base` is subtracted/added around all lookups; `idr_alloc_u32()` updates `*nextid` before publishing the pointer to avoid exposing uninitialized in-object IDs; IDA optimizes small low-bit allocations by storing bits directly in XArray value entries before expanding to a full bitmap object.

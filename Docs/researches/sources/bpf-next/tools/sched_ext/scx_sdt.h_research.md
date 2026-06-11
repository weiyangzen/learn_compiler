# Research: sources/bpf-next/tools/sched_ext/scx_sdt.h

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_sdt.h`
- Purpose: shared ABI/layout header for the arena scheduler’s allocator and stats structures.
- Important symbols: `struct scx_alloc_stats`, `struct sdt_pool`, `union sdt_id`, `struct sdt_desc`, `struct sdt_chunk`, `struct scx_allocator`, `struct scx_stats`, constants in `enum sdt_consts`.
- Dependencies: BPF/non-BPF split via `__arena`; assumes kernel integer types/macros are already available from includers.
- Integration role: fixes memory layout shared between BPF program and userspace loader; `sdt_desc`/`sdt_chunk` define the allocator tree’s binary shape.
- Risks: allocator dimensions are compile-time fixed (`SDT_TASK_LEVELS=3`, `ENTS_PER_PAGE_SHIFT=9`); any mismatch with actual allocator logic would break index math.
- Study notes: `union sdt_id` is the key lifetime/reuse mechanism: `idx` is tree slot, `genn` increments on recycle for “unique-ish” IDs.

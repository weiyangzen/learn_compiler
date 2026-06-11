# Research: sources/bpf-next/lib/zstd/compress/zstd_cwksp.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_cwksp.h`
- Purpose: implements zstd’s compression workspace arena, including phased allocation, alignment, reuse, and table-validity tracking.
- Important symbols/configuration: `ZSTD_cwksp`, allocation phases (`ZSTD_cwksp_alloc_*`), static/dynamic allocation mode enums, `ZSTD_CWKSP_ALIGNMENT_BYTES`, `ZSTD_cwksp_reserve_*()` family, `ZSTD_cwksp_clean_tables()`, `ZSTD_cwksp_clear()`, `ZSTD_cwksp_create()/free()/move()`.
- Dependencies: uses custom allocators from `../common/allocations.h`, shared internals, portability/compiler helpers, and alignment/power-of-two checks.
- Integration role: this is the memory backbone for `ZSTD_CCtx` internals. Match tables, entropy workspaces, buffers, and persistent objects are all packed into one region with explicit lifecycle phases to minimize realloc/clear costs.
- Risks: allocation order is strict; phase mistakes fail allocation. “Init once” buffers may contain stale data and are only safe for algorithms that can tolerate read-before-write without leakage. Table cleanliness tracking is subtle: overlapping buffer reservations invalidate prior “all values bounded” guarantees.
- Study notes: the long block comment is essential. Understand the layout (`[objects][tables ->] free [<- buffers][<- aligned][<- init once]`) and how `tableValidEnd` lets match tables be reused without full memset.

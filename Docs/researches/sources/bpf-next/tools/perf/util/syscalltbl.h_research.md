# Research: sources/bpf-next/tools/perf/util/syscalltbl.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/syscalltbl.h`
- Purpose: public API for syscall table lookup and iteration.
- Important symbols/config: name/id conversion plus sorted-index and glob-match traversal functions.
- Dependencies: none beyond standard integer types from included users.
- Integration role: thin header exposing generated-table lookup services without leaking table internals.
- Risks: no visible error enum; callers interpret `NULL` or `-1`.
- Study notes: the separate indexed iteration API suggests consumers may present sorted syscall lists rather than raw numeric order.

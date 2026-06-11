# Research: sources/bpf-next/kernel/trace/tracing_map.h

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/trace/tracing_map.h`
- Purpose: public data model and API for `tracing_map`, including limits, element/layout structs, ops callbacks, and sort interfaces.
- Important symbols: `struct tracing_map`, `struct tracing_map_elt`, `struct tracing_map_field`, `struct tracing_map_sort_key`, `struct tracing_map_ops`; macros `TRACING_MAP_ENTRY()` and `TRACING_MAP_ELT()` decode paged arrays.
- Dependencies/config: header assumes atomic64 support and page-sized paged arrays. Limits like `TRACING_MAP_KEYS_MAX`, `TRACING_MAP_FIELDS_MAX`, and `TRACING_MAP_VARS_MAX` shape all caller-visible capacity.
- Integration role: documents the contract expected by tracing clients: define fields first, initialize storage later, then insert/update/read/sort via exported helpers.
- Risks: several structure invariants are only implicit in comments, especially that at least one key and one value field are required before `tracing_map_init()`, and that sort field indices must match prior add calls.
- Study notes: the long overview comment is valuable; it explains why the table is 2x sparse, why elements are preallocated separately, and why sorting uses wrapper entries.

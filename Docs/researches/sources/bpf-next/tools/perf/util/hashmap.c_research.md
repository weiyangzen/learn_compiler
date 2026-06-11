# Research: sources/bpf-next/tools/perf/util/hashmap.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/hashmap.c`
- Purpose: generic non-thread-safe hashmap implementation adapted from libbpf style, supporting pointer-or-integer keys/values and multiple insertion strategies.
- Important symbols/config:
  - Lifecycle: `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, `hashmap__free()`.
  - Capacity growth: minimum 4 buckets, doubles by `cap_bits`, grows above 75% load.
  - Core ops: `hashmap_insert()`, `hashmap_find()`, `hashmap_delete()`.
  - Internal chaining helpers: `hashmap_add_entry()`, `hashmap_del_entry()`, `hashmap_find_entry()`.
- Dependencies: `hashmap.h`, standard allocation, Linux error-pointer helpers.
- Integration role: foundational container reused by expr, fncache, evsel per-package masks, and likely many other perf utilities.
- Risks:
  - No shrinking and no synchronization.
  - Ownership is caller-defined; `hashmap__clear()` frees entry nodes only, not pointed-to keys/values.
  - `hashmap_insert()` computes hash before growth using old `cap_bits`, but recomputes after growth correctly.
- Study notes:
  - Keep container semantics separate from ownership semantics; callers often free old keys/values around `hashmap__set()`.

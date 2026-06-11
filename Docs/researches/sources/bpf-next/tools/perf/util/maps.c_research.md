# Research: sources/bpf-next/tools/perf/util/maps.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/maps.c`
- Purpose: container and algorithms for sets of `struct map` objects, including locking, sorting, lookup, overlap repair, copying, and iteration.
- Important symbols/config:
  - `DECLARE_RC_STRUCT(maps)` stores sorted arrays by address and optionally by name, per-machine pointer, unwind backend state, refcount, and sort-status flags.
  - Core operations: `maps__insert()`, `maps__remove()`, `maps__find()`, `maps__find_by_name()`, `maps__find_symbol()`, `maps__copy_from()`.
  - Overlap handling: `maps__fixup_overlap_and_insert()` and `maps__merge_in()` split/replace/remove conflicting ranges.
  - Maintenance: `maps__fixup_end()`, `maps__load_first()`, `maps__for_each_map()`.
- Dependencies: `map`, `dso`, `thread`, rwsem locking, optional unwind/libdw integration, rc-check.
- Integration role: represents a process or kernel address space and provides the fast lookup foundation used by machines, callchain resolution, and symbolization.
- Risks:
  - Sorting/iteration has documented races: inserts can happen between write-lock sort and later read-lock iteration.
  - The overlap-fixup logic is complex and intentionally mutates/splits maps in place; correctness depends on ordering invariants.
  - Name-sorted array is optional and can be dropped on allocation failure, changing lookup performance characteristics.
- Study notes: read the “Locking/sorting note” first; then focus on `maps__find()` and `__maps__fixup_overlap_and_insert()` as the two most consequential code paths.

# Research: sources/binutils-gdb/sim/igen/filter.c

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/igen/filter.c`
- Purpose: ordered set implementation for comma-separated “filter” flags used by the IGEN generator.
- Important symbols/config: internal `struct _filter { char *member; filter *next; }`; `filter_parse` inserts sorted unique members from a CSV string; `filter_add` merges two sorted lists; query helpers include `filter_is_subset`, `filter_is_common`, `filter_is_member`, `is_filtered_out`, `filter_next`, and `dump_filter`.
- Dependencies: `misc.h` allocation macros (`ZALLOC`, `NZALLOC`), `lf` output abstraction, and standard C string routines.
- Integration role: foundational utility used throughout generator code to track instruction field-name sets, cache rule applicability, and selection logic.
- Risks: no free/destructor API is visible, so generated tooling likely leaks these short-lived structures; sorted-list semantics depend on all constructors preserving order; `filter_parse` repeatedly calls `strlen`/`strchr` and is optimized for simplicity, not scale.
- Study notes: `is_filtered_out` is effectively the inverse of subset membership for CSV strings and is used as a convenient higher-level predicate.

# Research: sources/bpf-next/kernel/range.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/range.c`
Purpose: utility operations for arrays of `struct range`: append, merge, subtract, clean/sort.

Important symbols/configuration: `add_range()`, `add_range_with_merge()`, `subtract_range()`, `clean_sort_range()`, `sort_range()`, and local comparator `cmp_range()`.

Dependencies: `linux/range.h`, `sort()`, `min/max`, `memmove()`, and `pr_err()` for slot exhaustion warnings.

Integration role: generic helper code for subsystems that manage address/extent ranges in fixed-size arrays, likely during early boot or resource setup.

Risks: semantics are half-open (`start >= end` treated as empty), and `subtract_range()` can silently fail to split when no free slot exists except for an error log. `add_range_with_merge()` does O(n) shifting and may reorder entries before a later sort.

Study notes: `clean_sort_range()` both compacts zeroed entries and sorts surviving ranges; callers that rely on slot positions should not assume stable ordering. The code does not coalesce adjacent-but-not-overlapping ranges unless the overlap test treats touching endpoints as common.

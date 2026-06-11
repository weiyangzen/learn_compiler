# Research: sources/bpf-next/include/linux/bsearch.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/bsearch.h`
Purpose: exposes a tiny generic binary search helper plus an extern non-inline variant. `__inline_bsearch()` walks a sorted array using caller-supplied `cmp_func_t`; it advances `base`/`num` carefully after greater-than comparisons. Dependency is `linux/types.h` for `size_t` and comparator typedefs; integration is as a low-overhead utility for sorted kernel tables. Risk/study note: correctness depends entirely on strict array sorting and comparator semantics; the inline implementation also assumes pointer arithmetic via `const char *`.

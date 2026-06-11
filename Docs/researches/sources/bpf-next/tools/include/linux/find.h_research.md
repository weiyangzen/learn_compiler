# Research: sources/bpf-next/tools/include/linux/find.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/find.h`
Purpose: bitmap search helpers shared with tool code. Important symbols: extern slowpaths `_find_*` and inline wrappers `find_next_bit`, `find_next_and_bit`, `find_next_zero_bit`, `find_first_bit`, `find_first_and_bit`, `find_first_zero_bit`. Dependencies/integration: only meant to be included through `linux/bitmap.h`; depends on `linux/bitops.h` plus macros like `small_const_nbits`, `GENMASK`, `__ffs`, and `ffz`. Risk/study note: the fastpaths only handle `small_const_nbits(size)` cases and assume a single-word bitmap in that branch.

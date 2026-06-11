# Research: sources/binutils-gdb/libiberty/sort.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/sort.c`
- Purpose: implements `sort_pointers(size_t n, void **pointers, void **work)`, a stable radix/counting sort over raw pointer byte values, using `work` as scratch space.
- Important symbols/config: local `digit_t` is `unsigned char`; `DIGIT_MAX` drives the `count[256]` histogram; endianness is detected at runtime; `UNIT_TEST` builds a standalone random-pointer sorter using `XNEWVEC`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `sort.h`, `memset`, `abort`; intended as a linear-time primitive for pointer-key ordering in libiberty. The big-endian offset calculation (`j = sizeof(void*)/sizeof(digit_t) - i`) looks off by one for byte indexing, which is worth auditing. It also aborts on odd pointer-byte counts and sorts by pointer representation, not object contents or portable address semantics.

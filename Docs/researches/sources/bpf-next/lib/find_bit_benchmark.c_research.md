# Research: sources/bpf-next/lib/find_bit_benchmark.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/find_bit_benchmark.c`
- Purpose: loadable benchmark module for C bitmap traversal APIs under dense and sparse workloads.
- Important symbols/config: `test_find_first_bit()`, `test_find_first_and_bit()`, `test_find_next_bit()`, `test_find_next_zero_bit()`, `test_find_last_bit()`, `test_find_nth_bit()`, `test_find_next_and_bit()`, and `find_bit_test()`; bitmaps are `__initdata` and sized by `BITMAP_LEN`.
- Dependencies/integration: uses `ktime_get()`, `get_random_bytes()`, `get_random_u32_below()`, standard bitmap APIs, and returns `-EINVAL` from `module_init()` so it can be reinserted without `rmmod`.
- Risks/study notes: it is a performance harness more than a correctness test, `test_find_first_bit()` destructively clears a copy of the bitmap, and logging uses `pr_err()` for visibility rather than error semantics.

# Research: sources/bpf-next/drivers/android/tests/binder_alloc_kunit.c

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/tests/binder_alloc_kunit.c`
- **Purpose:** Exhaustive KUnit coverage for binder allocator page allocation/free/LRU behavior across many buffer alignment and free-order combinations.
- **Important symbols/config:** `BUFFER_NUM`, `TOTAL_EXHAUSTIVE_CASES`, `enum buf_end_align_type`, helpers `binder_alloc_test_alloc_free()`, `permute_frees()`, `gen_buf_offsets()`, suite `binder_alloc_test_suite`.
- **Dependencies:** KUnit, anon inode + mmap test harness, allocator internals from `binder_alloc.h`/`binder_internal.h`, exported KUnit-visible symbols.
- **Integration role:** Validates allocator correctness, especially page sharing and LRU transitions, by driving a near-real mmap-backed binder_alloc instance.
- **Risks:** Test is combinatorially large and marked slow. It focuses on allocator/page-state invariants, not broader binder transaction semantics.
- **Study notes:** The most interesting part is the generated alignment matrix plus all free permutations; it documents expected allocator behavior better than prose comments elsewhere.

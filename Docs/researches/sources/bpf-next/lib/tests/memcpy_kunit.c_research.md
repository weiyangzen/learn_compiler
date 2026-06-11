# Research: sources/bpf-next/lib/tests/memcpy_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/memcpy_kunit.c`
- Purpose: regression tests for `memcpy()`, `memmove()`, `memset()`, plus helper APIs `memset_after()` and `memset_startat()`.
- Important symbols: `struct some_bytes` provides a 32-byte union view with intentional padding; macros `check` and `compare` validate byte-exact layouts; slow tests are `memcpy_large_test`, `memmove_test`, `memmove_large_test`, `memmove_overlap_test`.
- Dependencies/config: KUnit plus slab/mm headers and random bytes; uses global buffers `larger_array`, `large_src`, `large_dst`, `large_zero`.
- Integration role: covers static initialization, direct assignment, partial overwrite, argument side-effect rules, overlapping `memmove`, large non-overlapping copies, and exhaustive-ish overlap windows with `next_step()`/`inner_loop()`.
- Risks/study notes: large tests are intentionally expensive and marked `KUNIT_CASE_SLOW`; correctness is bytewise and architecture-independent, but performance/path selection is only indirectly exercised.

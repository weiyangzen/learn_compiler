# Research: sources/bpf-next/lib/test_bitmap.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/test_bitmap.c`
- Purpose: large module self-test suite for bitmap APIs, covering correctness, parsing/printing, iterators, read/write helpers, constant-evaluation expectations, and some microbenchmarks.
- Important symbols: `expect_eq_*` helpers, many `test_*()` functions, `KSTM_MODULE_LOADERS(test_bitmap)`, and global counters from `kselftest_module.h`.
- Dependencies/config: broad bitmap API surface, selftest module harness, parser/printer helpers, `ktime_get()` for performance measurements, and compile-time checks (`BUILD_BUG_ON`).
- Integration role: executable specification for bitmap semantics, including edge cases like `nbits == 0`, clump iteration, `bitmap_cut`, `bitmap_parse/list`, and `bitmap_read/write`.
- Risks: mixes correctness tests with performance logging and compile-time optimizer assumptions (`test_bitmap_const_eval()`), so failures may come from toolchain/config behavior as well as runtime bugs. Some tests assume 32/64-bit architectures explicitly.
- Study notes: this file is valuable as API documentation. The densest behavioral coverage is in parsing/printing tests and `bitmap_read/write` helper validation.

# Research: sources/bpf-next/lib/tests/overflow_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/overflow_kunit.c`
- Purpose: broad KUnit coverage for arithmetic overflow helpers, shift overflow detection, allocation saturation helpers, type-compatibility macros, and flex-array size helpers.
- Important symbols: large typed test tables via `DEFINE_TEST_ARRAY*`; macro-generated test functions `DEFINE_TEST_FUNC*`; shift checker `TEST_ONE_SHIFT`; allocator harness `DEFINE_TEST_ALLOC`; `DEFINE_FLEX_test`.
- Dependencies/config: KUnit/device support, `linux/overflow.h`, allocator APIs, `BITS_PER_LONG`, and compiler/version gates (`CONFIG_CC_IS_CLANG`, `__clang_major__`, `CONFIG_CC_HAS_COUNTED_BY`).
- Integration role: validates `check_{add,sub,mul}_overflow`, `wrapping_*`, `check_shl_overflow`, `size_{add,sub,mul}`, `flex_array_size`, `struct_size`, `overflows_type`, `castable_to_type`, and stack flex helpers against many boundary cases.
- Risks/study notes: heavy macro metaprogramming makes failures harder to localize; some cases are skipped for older Clang due to unwanted libcalls, so suite coverage is compiler-dependent.

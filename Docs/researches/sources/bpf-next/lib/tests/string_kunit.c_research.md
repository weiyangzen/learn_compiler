# Research: sources/bpf-next/lib/tests/string_kunit.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/string_kunit.c`
Purpose: KUnit coverage for core string/memory helpers plus optional microbenchmarks. It exercises `memset16/32/64`, `strlen/strnlen`, `strchr/strrchr/strnchr`, `strspn/strcspn`, compare families (`strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`), copy/concat helpers (`strscpy[_pad]`, `strcat`, `strncat`, `strlcat`), fixed-width conversions (`strtomem[_pad]`, `memtostr[_pad]`), and `strends`.

Important symbols/config: helper macros like `STRCMP_TEST_EXPECT_*`, `STRING_BENCH_BUF`, and `STRING_BENCH`; benchmark code is gated by `CONFIG_STRING_KUNIT_BENCH`. Memory sources vary deliberately (`kunit_kzalloc`, `vmalloc`) to hit alignment/page-boundary behavior.

Dependencies/integration: depends on KUnit, generic string APIs in `<linux/string.h>`, PRNG/ktime helpers for benchmarks, and `kunit_test_suites()` registration. It is a regression harness for libc-like kernel helpers, including ABI-relevant semantics such as truncation return codes and NUL padding.

Risks/study notes: tests are exhaustive in some dimensions and can be expensive; benchmark results are deterministic via `STRING_BENCH_SEED` but still architecture-sensitive. `strscpy_check()` is the most behavior-rich helper here, especially for `-E2BIG`, padding, and overflow-sentinel validation.

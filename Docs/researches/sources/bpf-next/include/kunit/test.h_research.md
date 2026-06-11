# Research: sources/bpf-next/include/kunit/test.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/test.h`
- Purpose: primary KUnit public API for describing suites/cases, test execution context, resource-managed allocations, skipping/logging, and assertion/expectation macros.
- Important symbols/configuration: `struct kunit_case`, `struct kunit_suite`, `struct kunit`, and `struct kunit_params` define the test model; suite registration uses ELF sections via `kunit_test_suites()` / `kunit_test_init_section_suites()`; parameterized testing uses `KUNIT_CASE_PARAM*`, `KUNIT_ARRAY_PARAM*`, and `kunit_register_params_array()`; assertions funnel through `_KUNIT_FAILED()` and `__kunit_do_failed_assertion()`.
- Dependencies/integration: pulls in `kunit/assert.h`, `kunit/try-catch.h`, many kernel core headers, and later includes `kunit/resource.h`; `struct kunit` embeds a `spinlock_t`, `resources` list, `try_catch`, logging stream, status, and parameter state used by other KUnit headers.
- Risks: extensive macro metaprogramming means control flow is non-obvious; assertion macros may abort via `__kunit_abort()`; concurrent mutation rules are subtle, especially around `test->status`, `test->resources`, and multi-threaded tests.
- Study notes: this header is both ABI-like surface and implementation glue; section-based suite registration and parameter-array helpers are the main integration points to trace when learning KUnit internals.

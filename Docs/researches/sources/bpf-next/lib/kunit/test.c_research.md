# Research: sources/bpf-next/lib/kunit/test.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/test.c`
- Purpose: main KUnit runtime: test initialization, execution, try/catch isolation, logging, parameterized tests, stats, suite/module registration, and test-managed heap helpers.
- Important symbols/configuration: module params `enable`, `timeout`, `stats_enabled`; execution path `kunit_run_tests()` -> `kunit_run_one_test()` -> `kunit_run_case_catch_errors()`; memory helpers `kunit_kmalloc_array()`, `kunit_kfree()`, `kunit_kstrdup_const()`, teardown `kunit_cleanup()`.
- Dependencies/integration: ties together KUnit resources, string streams, try/catch, debugfs, device bus setup, static branches, module notifiers, and suite filtering/execution helpers.
- Risks/study notes: parameterized test TODOs are visible: some parameter cleanup paths are not wrapped in try/catch. `kunit_cleanup()` is LIFO by design and clears `current->kunit_test`; this ordering underpins resource, action, and device cleanup semantics everywhere else.

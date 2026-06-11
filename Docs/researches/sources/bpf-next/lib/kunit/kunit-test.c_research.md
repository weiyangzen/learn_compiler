# Research: sources/bpf-next/lib/kunit/kunit-test.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/kunit-test.c`
- Purpose: broad in-tree test suite for KUnit core infrastructure: try/catch, fault handling, managed resources/actions, logging, status transitions, current-test tracking, device helpers, and static stubs.
- Important symbols/configuration: `kunit_try_catch_test_suite`, `kunit_fault_test_suite`, `kunit_resource_test_suite`, `kunit_log_test_suite`, `kunit_status_test_suite`, `kunit_current_test_suite`, `kunit_device_test_suite`, `kunit_stub_test_suite`; gated pieces use `CONFIG_KUNIT_FAULT_TEST`, `IS_BUILTIN(CONFIG_KUNIT_TEST)`, and `CONFIG_KUNIT_DEBUGFS`.
- Dependencies/integration: exercises APIs from `kunit/test.h`, `kunit/device.h`, `kunit/static_stub.h`, internal `string-stream.h`, and `try-catch-impl.h`; `kunit_test_suites(...)` registers everything as a module test bundle.
- Risks/study notes: many tests intentionally mutate `current->kunit_test`, rely on cleanup ordering, and probe error/fault paths; resource/action tests are especially useful for understanding KUnit’s LIFO cleanup and reference semantics.

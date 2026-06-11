# Research: sources/bpf-next/include/kunit/test-bug.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/test-bug.h`
- Purpose: lightweight bridge for non-test code to detect and report into an active KUnit test.
- Important symbols/configuration: declares static key `kunit_running`; `struct kunit_hooks_table` currently exposes `fail_current_test` and `get_static_stub_address`; `kunit_get_current_test()` returns `current->kunit_test` only when the static branch is enabled; `kunit_fail_current_test()` conditionally routes failures into KUnit.
- Dependencies/integration: requires `CONFIG_KUNIT` for real behavior, `linux/jump_label.h` for static branching, and scheduler state via `current`.
- Risks: `kunit_fail_current_test()` only affects the current task’s test; callers outside the test task or with KUnit disabled get a silent no-op.
- Study notes: the static key keeps production overhead low while still allowing test-aware behavior in shared code.

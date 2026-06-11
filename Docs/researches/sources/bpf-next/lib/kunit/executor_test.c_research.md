# Research: sources/bpf-next/lib/kunit/executor_test.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/executor_test.c`
- Purpose: self-tests for executor filtering and parsing logic.
- Important symbols/config: validates glob parsing, suite/test filtering, empty-filter results, attribute parsing/filtering, and `skip` filter action behavior using fake suites.
- Dependencies: executor internals included directly into the builtin test path, KUnit attributes API.
- Integration role: regression coverage for suite-set copying and filter semantics.
- Risks: tests rely on synthetic suites allocated in test memory and copied again by filtering; helper cleanup via registered action is important to avoid leaks.
- Study notes: `alloc_fake_suite()` writes into the usually-const suite shape, reflecting that these are test-only fabricated objects.

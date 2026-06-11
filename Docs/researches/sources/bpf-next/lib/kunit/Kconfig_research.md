# Research: sources/bpf-next/lib/kunit/Kconfig

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/Kconfig`
- Purpose: configuration surface for KUnit core, debugfs integration, self-tests, example tests, autorun/default filters, and related options.
- Important symbols/config: `KUNIT` root tristate; optional `KUNIT_DEBUGFS`, `KUNIT_FAULT_TEST`, `KUNIT_TEST`, `KUNIT_EXAMPLE_TEST`, `KUNIT_ALL_TESTS`, `KUNIT_DEFAULT_ENABLED`, `KUNIT_AUTORUN_ENABLED`, default filter strings/timeouts, and `KUNIT_UML_PCI`.
- Dependencies: `select GLOB` for glob filtering; several defaults hinge on `KUNIT_ALL_TESTS`, `PANIC_ON_OOPS`, or `UML`.
- Integration role: controls which pieces of `lib/kunit/` build and how test execution defaults behave at boot.
- Risks: enabling “all tests” or fault tests can change boot behavior and emit deliberate BUG traces; default timeout is multiplied by speed class, so slow tests can become very long.
- Study notes: filter defaults are compile-time strings later exposed as module parameters in the executor.

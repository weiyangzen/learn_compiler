# Research: sources/bpf-next/lib/kunit/Makefile

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/Makefile`
- Purpose: defines how KUnit core, hooks, tests, and example suites are linked.
- Important symbols/config: `kunit-objs` aggregates framework pieces; `hooks.o` is built-in whenever `CONFIG_KUNIT` is set, even if KUnit itself is modular; debugfs and several tests are gated by config and sometimes `=y` only.
- Dependencies: driven directly by `CONFIG_KUNIT*` symbols from Kconfig.
- Integration role: encodes the split between framework runtime, always-built hooks, optional debugfs, and self/example tests.
- Risks: some tests only compile built-in (`string-stream-test.o`, `assert_test.o`), so module-vs-builtin behavior matters.
- Study notes: object composition shows the core framework is spread across multiple files but linked as one `kunit.o`.

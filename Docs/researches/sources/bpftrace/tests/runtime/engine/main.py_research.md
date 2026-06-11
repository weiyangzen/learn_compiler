# Research: sources/bpftrace/tests/runtime/engine/main.py

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/engine/main.py`
Purpose: top-level runtime test orchestrator and filter/allowlist manager. Important symbols: `main()` loads tests via `TestParser.read_all()`, applies positive/negative regex filters from `--filter` or `TEST_FILTER`, tracks failed/skipped/timeouted tests, and prints gtest-style summaries. Dependencies/integration: depends on `parser.TestParser` and `runner.Runner`, including skip/fail formatting helpers `ok/fail/warn`. Risks/study notes: filter parsing uses `:` splitting with `-pattern` negation; allowlist matching is exact `suite.test` text.

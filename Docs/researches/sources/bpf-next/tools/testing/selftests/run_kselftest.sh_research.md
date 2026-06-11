# Research: sources/bpf-next/tools/testing/selftests/run_kselftest.sh

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/run_kselftest.sh`
Purpose: top-level installed-selftests runner that filters `collection:test` entries, delegates execution to `kselftest/runner.sh`, and emits KTAP plan/totals. Key configuration: `kselftest-list.txt` drives available tests; flags support summaries, per-test logs, dry-run, netns, timeout override, collection/test inclusion, and skip lists. Dependencies/integration: shells out to `run_many`, uses `grep/sed/cut/sort/uniq/wc`, optionally logs to `/dev/kmsg`, and returns `KSFT_FAIL` only when failures exist and `ERROR_ON_FAIL=true`. Risks/study notes: filtering is regex/word-splitting driven, so odd test names could behave badly; collection resolution and skip handling are plain text transforms, not structured parsing.

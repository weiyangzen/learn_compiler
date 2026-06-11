# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/gact.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/gact.json`
Purpose: large matrix for generic action (`gact`) behavior including simple actions, batches, random modes, reference handling, and flush semantics. Important symbols/config: tests pass/pipe/reclassify/drop/continue, invalid actions, index bounds, list/get/delete/replace, bulk add/delete shell loops, cookies, `no_percpu`, invalid goto-chain replacement, and flushing referenced actions. Dependencies/integration: namespace plugin and tc CLI output regexes; some cases install filters to pin action references. Risks/study notes: referenced-action flush cases are integration-heavy because success/failure depends on kernel refcount/bind semantics and asynchronous cleanup timing.

# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/simple.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/simple.json`
- Purpose: lightweight action-lifecycle tests for the `simple` action and batch rollback behavior.
- Important configuration: payload is `sdata "..."`; verification is entirely text-based against `Simple <...>` dumps. Standard flush-first setup is used, with `nsPlugin` required throughout.
- Coverage highlights: add, change, duplicate index rejection, list, delete, flush, replace rejection for `goto chain`, and two important cleanup tests that validate failed batch `add`/`change` operations do not leave residual actions behind.
- Dependencies/integration role: acts as a small-surface regression target for generic action CRUD and transactional batch semantics in tc-testing.
- Risks: string-matching depends on preserved capitalization and angle-bracket formatting in tc output; batch cleanup tests infer transactional behavior indirectly by attempting later successful adds.
- Study notes: this file is a good reference for tc-testing’s handling of multi-action commands in one CLI invocation, especially rollback expectations after partial failure.

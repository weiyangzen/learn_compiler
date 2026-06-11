# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/connmark.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/connmark.json`
Purpose: action catalog for `connmark` parser and object lifecycle testing. Important symbols/config: exercises control actions, `zone` handling, invalid zones/unsupported args, replacement, cookies, and deletion paths; all cases require `nsPlugin`. Dependencies/integration: uses namespace-isolated tc invocation and regex-based verification against `action get/list` output. Risks/study notes: emphasizes argument parsing and index management rather than live packet semantics.

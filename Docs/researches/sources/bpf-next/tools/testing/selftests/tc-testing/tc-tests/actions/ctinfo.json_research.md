# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ctinfo.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/ctinfo.json`
Purpose: declarative tests for `ctinfo` action creation, attributes, lifecycle, and invalid control/index cases. Important symbols/config: exercises default config, `dscp`, `cpmark`, `zone`, action controls, replace/delete/list/flush, duplicate/invalid indexes, and invalid goto-chain replacement. Dependencies/integration: namespace plugin plus tc action CLI output verification. Risks/study notes: mainly front-end/object semantics; useful for understanding how metadata fields are rendered in tc output.

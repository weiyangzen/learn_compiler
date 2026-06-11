# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/teql.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/teql.json`
Purpose: tests `teql` qdisc creation across one or multiple dummy devices, stats listing, deletion, and rejection as a child qdisc. Important configuration differs from most files because it directly creates dummy links in `setup` and, in the negative case, verifies structured JSON output with `matchJSON: []` instead of regex text. Integration role: extends tc selftests beyond namespace-only cases into device creation and JSON-mode verification. Risks/study notes: the `teql0` naming assumption is hard-coded; the child-qdisc rejection test depends on JSON schema stability from `tc -s -j`.

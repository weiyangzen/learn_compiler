# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/ingress.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/ingress.json`
Purpose: declarative tc-testing cases for ingress qdisc lifecycle and visibility on `$DUMMY`. Important fields are `cmdUnderTest`, `expExitCode`, `verifyCmd`, regex-based `matchPattern`/`matchCount`, and `plugins.requires = nsPlugin`, which means namespace-backed setup is mandatory. Integration role: feeds `tdc.py` as data, covering add/delete, duplicate/nonexistent behavior, unsupported arguments, and the fact that ingress exposes no classes (`class show` expected count 0). Risks/study notes: relies on exact `tc qdisc show` formatting (`qdisc ingress ffff:`), so output-format changes can break tests without behavior regressions.

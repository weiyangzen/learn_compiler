# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/mqprio.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/mqprio.json`
Purpose: validates `mqprio` root qdisc creation, deletion, class reporting, and rejection on unsupported devices. Important symbols are the explicit `num_tc`, `map`, `queues`, and `hw 0` arguments, with output matching full mqprio configuration strings, plus class count `16` for the 8-queue setup. Integration role: tc selftest coverage for multi-queue priority scheduling semantics on netdevsim. Risks/study notes: regexes depend on specific formatting of expanded traffic-class map/queue tuples; the delete-twice tests delete by `handle 1:` rather than explicitly naming `mqprio`, which is broader than the test name suggests.

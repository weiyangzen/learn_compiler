# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/skbprio.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/skbprio.json`
Purpose: validates `skbprio` defaults, limit changes, and class dump size. Important configuration is the queue `limit` and expected `class skbprio 1:` count of `64`, reflecting the default class fanout. Integration role: covers a small but distinct qdisc with mutable limit semantics. Risks/study notes: class count is tightly coupled to current implementation defaults; a behavioral change to class exposure would need synchronized test updates.

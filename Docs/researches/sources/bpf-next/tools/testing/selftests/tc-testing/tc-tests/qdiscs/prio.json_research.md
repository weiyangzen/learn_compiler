# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/prio.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/prio.json`
Purpose: comprehensive `prio` qdisc test data covering handle parsing, band/priomap validation, replace/delete/duplicate handling, and class exposure. Important options are `bands`, 16-entry `priomap`, edge-case handles like `ffff:` and invalid `10000:` or malformed `123^`, with class count `3` for the default bands. Integration role: exercises both tc userland validation and kernel-side rejection paths via differing exit codes (`1`, `2`, `255`). Risks/study notes: some verifiers appear inconsistent with the test intent, notably the delete-twice case matching `qdisc ingress ffff:` instead of `prio`, suggesting at least one copied matcher.

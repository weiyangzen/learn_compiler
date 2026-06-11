# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/multiq.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/multiq.json`
Purpose: data-driven tests for `multiq` qdisc add/list/delete behavior on netdevsim devices. Important configuration is `handle 1: multiq`, expected `bands 8`, and class enumeration via `class multiq 1:[0-9]+ parent 1:`. Integration role: covers multi-queue scheduling support and negative cases for missing qdisc or single-queue devices. Risks/study notes: one delete-twice verifier looks for `qdisc mqprio 1: root`, which is inconsistent with the file’s `multiq` focus and could hide a bad expectation or copy/paste error.

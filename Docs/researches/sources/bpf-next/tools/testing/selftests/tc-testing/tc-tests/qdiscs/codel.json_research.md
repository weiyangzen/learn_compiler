# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/codel.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/codel.json`
Purpose: creation/change/delete coverage for `codel`, plus one limit-trimming regression with injected traffic. Important knobs are `limit`, `target`, `interval`, `ecn`, `ce_threshold`, and one `scapy` case that shrinks queue limit from 10 to 1. Dependencies: `nsPlugin`, optionally `scapyPlugin` and paired `$DEV0/$DEV1`. Integration role: validates both static parameter echo and a dynamic queue-reconfiguration path. Risks/study notes: the trimming test only asserts the new config string, not post-trim stats, so it is lighter than the deeper qdisc regressions in `infra/qdiscs.json`.

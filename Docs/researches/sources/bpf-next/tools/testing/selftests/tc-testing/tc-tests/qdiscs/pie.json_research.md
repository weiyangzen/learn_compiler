# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/pie.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/pie.json`
Purpose: a single focused test that changes a PIE qdisc’s `limit` after enqueuing packets. Important dependencies are both `nsPlugin` and `scapyPlugin`; setup installs `pie limit 10`, Scapy injects 10 packets, then `cmdUnderTest` trims the limit to `1` and verifies the displayed configuration. Integration role: this checks that `change` can shrink a live queue’s configured limit without failing. Risks/study notes: it validates only textual config, not actual queue length or drop behavior, so it is a parser/control-plane check more than a datapath check.

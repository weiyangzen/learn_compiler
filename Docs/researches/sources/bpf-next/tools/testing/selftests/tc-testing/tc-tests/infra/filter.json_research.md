# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/filter.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/filter.json`
Purpose: small infrastructure regression set for generic filter/chain error handling on shared blocks and deleted priority-0 chains. Important cases are adding an empty filter on shared block 1 for `fw`, adding `flow` without `baseclass`, and re-adding after `filter del ... chain 0 parent 1: prio 0`. Dependencies: `nsPlugin`, `clsact`, `ingress_block`/`egress_block`, and `chain add`. Integration role: guards front-end config-time validation and a historical soft-lockup path around chain deletion. Risks/study notes: coverage is narrow but high-signal; failures are validated by absence in `filter show block 1`, so the suite assumes no implicit placeholder objects are created.

# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/etf.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/etf.json`
Purpose: basic `etf` qdisc create/delete coverage. Important knobs are mandatory `clockid CLOCK_TAI`, optional `delta`, `deadline_mode`, and `skip_sock_check`, all verified via normalized `qdisc show` text (`clockid TAI`, on/off flags). Dependencies: `nsPlugin` only. Integration role: ensures ETF front-end argument handling and echo formatting remain stable. Risks/study notes: there is no traffic-scheduling validation here; the suite only proves configuration acceptance and visible state.

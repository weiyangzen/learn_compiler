# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/choke.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/choke.json`
Purpose: creation/change/delete coverage for `choke` with default and custom RED-like thresholds. Important knobs are `limit`, `bandwidth`, `min`, `max`, `ecn`, `burst`, and the distinction between `replace` and `change`; all verification is against compact `qdisc show` text. Dependencies: `nsPlugin` only. Integration role: ensures CHOKE option parsing and normalized echo are stable. Risks/study notes: `burst` is not directly asserted in output, so that case mostly checks command acceptance; all tests assume the default computed `min/max` behavior for the given `limit`.

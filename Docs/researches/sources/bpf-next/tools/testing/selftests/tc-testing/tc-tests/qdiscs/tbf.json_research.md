# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/tbf.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/tbf.json`
Purpose: TBF qdisc creation and mutation tests for rate shaping parameters such as `limit`, `burst`, `mtu`, `peakrate`, `latency`, `overhead`, and `linklayer`. Important symbols are the expected normalized output conversions like `rate 20Kbit`, `burst 1696b` for ATM, and `lat 200ms` after `change`. Integration role: covers parser normalization and mutable shaping configuration. Risks/study notes: output-based verification depends on tc’s human-readable unit conversion behavior, which is stable but userland-specific.

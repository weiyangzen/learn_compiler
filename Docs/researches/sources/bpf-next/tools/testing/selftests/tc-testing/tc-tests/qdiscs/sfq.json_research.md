# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/sfq.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/sfq.json`
Purpose: extensive SFQ coverage for defaults, configuration knobs, RED-in-SFQ options, class absence, and input validation around derived limits and perturb timer bounds. Important items include external script `./scripts/sfq_rejects_limit_1.py`, plus tests that compute invalid derived limits from `limit/depth/flows/divisor` combinations. Integration role: mixes parser checks with one script-based regression check for rejected limit `1`. Risks/study notes: because most verifiers match the normalized `qdisc show` string, behavior regressions in queueing fairness would not be caught; reliance on the external script adds an extra non-JSON dependency not shown here.

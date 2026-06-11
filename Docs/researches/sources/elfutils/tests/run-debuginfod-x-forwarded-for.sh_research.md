# Research: sources/elfutils/tests/run-debuginfod-x-forwarded-for.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-x-forwarded-for.sh`
- Purpose/integration: regression for forwarded-request hop limiting. It starts two in-memory debuginfod servers pointing at each other, with `--forwarded-ttl-limit 0` and `1`, then performs failing lookups through each to confirm one server stops forwarding while the other logs normal not-found behavior.
- Risks/study notes: coupled to exact log strings, including the misspelled `forwared-ttl-limit`. Coverage is narrow but important for loop prevention in multi-server topologies.

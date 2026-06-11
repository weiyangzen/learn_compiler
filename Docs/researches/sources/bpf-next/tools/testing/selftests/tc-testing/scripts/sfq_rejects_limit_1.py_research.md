# Research: sources/bpf-next/tools/testing/selftests/tc-testing/scripts/sfq_rejects_limit_1.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/scripts/sfq_rejects_limit_1.py`
Purpose: pyroute2-based helper verifying that kernel-side SFQ rejects a queue `limit=1`, bypassing `tc` CLI frontend validation. Important symbols/config: `IPRoute()`, lookup of interface from `argv[1]`, success if `NetlinkError` is raised, failure otherwise. Dependencies/integration: executable helper script for a tc test case. Risks/study notes: very narrow single-assertion helper; assumes the target interface exists and pyroute2 is installed.

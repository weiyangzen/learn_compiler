# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/gate.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/gate.json`
Purpose: declarative tests for `gate` action scheduling parameters and lifecycle. Important symbols/config: covers `priority`, `sched-entry`, `base-time`, `cycle-time`, `cycle-time-ext`, replace/delete/list/flush, duplicate/invalid indexes, and cookies. Dependencies/integration: namespace plugin plus tc output regex matching on time conversions like `200s` or `20s`. Risks/study notes: time-format rendering is part of the asserted ABI here; delete test verification uses `action get action bpf index 302`, which looks like a likely copy-paste error.

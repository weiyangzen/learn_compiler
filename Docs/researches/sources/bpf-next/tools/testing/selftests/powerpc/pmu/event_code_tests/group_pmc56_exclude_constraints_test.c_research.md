# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_pmc56_exclude_constraints_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_pmc56_exclude_constraints_test.c`
Purpose: checks PMC5/PMC6 are excluded from normal group constraint bit matching. Important symbols/config: group of `0x500fa`, `0x600f4`, and `0x22C040`; leader plus grouped siblings are all expected to open. Integration role: covers the special-case scheduler path for PMC5/6. Risks/study notes: comments imply this is about constraint exclusion, so a failure could mean either special counters are being treated too strictly or group semantics regressed.

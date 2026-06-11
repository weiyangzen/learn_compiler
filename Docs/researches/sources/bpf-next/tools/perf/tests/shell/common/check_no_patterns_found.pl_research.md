# Research: sources/bpf-next/tools/perf/tests/shell/common/check_no_patterns_found.pl

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/check_no_patterns_found.pl`
- Purpose: negative matcher for forbidden output.
- Important symbols/config: fails if any provided regex appears in stdin.
- Dependencies/integration: often used to assert absence of segfaults or unexpected messages.
- Risks/study notes: intentionally simple; useful to pair with the positive and whitelist checkers.

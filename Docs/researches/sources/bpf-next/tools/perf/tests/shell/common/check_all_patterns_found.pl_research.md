# Research: sources/bpf-next/tools/perf/tests/shell/common/check_all_patterns_found.pl

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/check_all_patterns_found.pl`
- Purpose: presence checker for required regex patterns.
- Important symbols/config: scans stdin, records which regexes matched, then fails if any expected pattern was never seen.
- Dependencies/integration: complementary to `check_all_lines_matched.pl`.
- Risks/study notes: does not enforce counts or exclusivity, only existence.

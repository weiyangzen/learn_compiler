# Research: sources/bpf-next/tools/perf/tests/shell/common/check_all_lines_matched.pl

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/check_all_lines_matched.pl`
- Purpose: strict line-by-line validator used by shell tests.
- Important symbols/config: every stdin line must match at least one regex from `@ARGV`; verbosity and max printed mismatches are controlled by environment.
- Dependencies/integration: called from many shell tests to enforce exact output shape.
- Risks/study notes: any extra banner/noise line causes failure, which is intentional.

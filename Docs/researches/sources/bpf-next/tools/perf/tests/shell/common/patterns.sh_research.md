# Research: sources/bpf-next/tools/perf/tests/shell/common/patterns.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/patterns.sh`
- Purpose: central regex catalog for shell-test output validation.
- Important symbols/config: exports reusable patterns for numbers, dates, addresses, events, paths, perf record/report/trace lines, task names, and segfault detection.
- Dependencies/integration: consumed by shell scripts and Perl validators via environment-variable expansion.
- Risks/study notes: locale is assumed to be `C`; output-format changes ripple widely because many tests share these patterns.

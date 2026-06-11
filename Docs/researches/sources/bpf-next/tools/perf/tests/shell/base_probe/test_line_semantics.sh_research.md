# Research: sources/bpf-next/tools/perf/tests/shell/base_probe/test_line_semantics.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_line_semantics.sh`
- Purpose: validates semantic parsing of `perf probe --line` arguments.
- Important symbols/config: `VALID_PATTERNS` and `INVALID_PATTERNS` are fed directly to `perf probe --line`, checking absence or presence of “Semantic error”.
- Dependencies/integration: shared init helpers; requires kprobe support.
- Risks/study notes: good quick map of accepted line-descriptor grammar visible from tests alone.

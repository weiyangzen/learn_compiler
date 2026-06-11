# Research: sources/bpf-next/scripts/tracing/ftrace-bisect.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/tracing/ftrace-bisect.sh`
- Purpose: assists manual binary search over ftrace filter candidates by splitting a full function list into test and non-test halves.
- Important symbols/configuration: takes `full-file`, `test-file`, `non-test-file`; counts lines, stops when one function remains, confirms before overwriting existing outputs, uses `sed` slices.
- Dependencies/integration: designed around `/sys/kernel/tracing/set_ftrace_filter` workflows described in comments, but the script itself only manipulates files.
- Risks/study notes: entirely manual-state driven; incorrect file moves between iterations will invalidate the bisect. Uses obsolete backticks and unquoted expansions, so paths with spaces are unsafe.

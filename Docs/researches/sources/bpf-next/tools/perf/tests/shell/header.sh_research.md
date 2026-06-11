# Research: sources/bpf-next/tools/perf/tests/shell/header.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/header.sh`
- Purpose: validates `perf report --header-only -I` for file and pipe inputs.
- Important symbols/config: records `perf test -w noploop`, dumps header, and checks for common fields like `captured`, `hostname`, `os release`, `cpuid`, `cmdline`, `perf version`, and memory/sibling topology.
- Dependencies/integration: uses record/report flow only.
- Risks/study notes: purely presentation-facing; field labels must remain stable.

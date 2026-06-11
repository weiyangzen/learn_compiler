# Research: sources/bpf-next/tools/perf/util/srccode.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/srccode.h`
- Purpose: public API for lightweight source-file line lookup state.
- Important symbols/config: `struct srccode_state` tracks current file/line; `srccode_state_init()` zeroes it; `find_sourceline()` exposes the core line-slice lookup.
- Dependencies/integration: consumers are expected to pair state init/free and call into `srccode.c` for actual file access.
- Risks/study notes: the header declares `srccode_state_free()` but this implementation subset does not show it, so ownership details for `srcfile` strings are outside this prompt.

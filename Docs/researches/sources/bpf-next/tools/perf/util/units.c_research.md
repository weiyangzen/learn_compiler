# Research: sources/bpf-next/tools/perf/util/units.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/units.c`
Miscellaneous unit parsing/formatting helpers. `parse_tag_value()` parses suffixed numeric values using caller-provided tag tables; `convert_unit*()` scales decimal K/M/G; `unit_number__scnprintf()` scales binary B/K/M/G by 1024. Dependencies are minimal. Risk is that decimal scaling and binary scaling coexist in different helpers, so callers must choose intentionally.

# Research: sources/bpf-next/tools/perf/trace/beauty/kcmp_type.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/kcmp_type.sh`
Generator script that scrapes `kcmp.h` and emits `static const char *kcmp_types[]` indexed by enum value. It depends on header formatting matching the regex and explicitly excludes `KCMP_TYPES`; brittleness comes from regex/xargs parsing and from relying on the copied UAPI header layout rather than a structured parser.

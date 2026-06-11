# Research: sources/bpf-next/tools/perf/trace/beauty/signum.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/signum.c`
Maps signal numbers to `SIG*` names with optional prefix suppression and a hex fallback for unknown/nonportable values. It includes several conditional platform signals (`SIGEMT`, `SIGSTKFLT`, `SIGSWI`), so output is intentionally host-header dependent.

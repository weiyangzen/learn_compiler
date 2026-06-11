# Research: sources/bpf-next/tools/perf/trace/beauty/mremap_flags.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/mremap_flags.sh`
Generates `MREMAP_*` flag names from `linux/mman.h`, plus fallback `#define`s for build portability. It is a conventional grep/sed/xargs generator; risk is limited to regex/header drift.

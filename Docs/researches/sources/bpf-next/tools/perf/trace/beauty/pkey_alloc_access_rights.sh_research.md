# Research: sources/bpf-next/tools/perf/trace/beauty/pkey_alloc_access_rights.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/pkey_alloc_access_rights.sh`
Generates the `PKEY_*` access-right array from `mman-common.h`, indexing by `ilog2(bit)+1`. It is a standard single-header extractor; like sibling scripts, it assumes power-of-two hex constants and stable macro formatting.

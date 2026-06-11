# Research: sources/bpf-next/tools/perf/trace/beauty/sync_file_range.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sync_file_range.sh`
Extracts `SYNC_FILE_RANGE_*` macros from `fs.h` and emits the standard `ilog2(bit)+1` indexed table. This is routine generator plumbing; it assumes all interesting flags are standalone numeric constants.

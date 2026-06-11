# Research: sources/bpf-next/tools/perf/trace/beauty/sync_file_range.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sync_file_range.c`
Formats `sync_file_range` flags with special collapsing of the common triple-bit combination into `WRITE_AND_WAIT`, then appends remaining single-bit flags from a generated array. It depends on `linux/fs.h` plus local fallback defines; the composition logic is the interesting part because it renders a semantic macro that is not itself a single bit.

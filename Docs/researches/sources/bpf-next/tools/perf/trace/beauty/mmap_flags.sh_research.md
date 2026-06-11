# Research: sources/bpf-next/tools/perf/trace/beauty/mmap_flags.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/mmap_flags.sh`
Generates `MAP_*` flag tables and compatibility `#define`s from arch and generic `mman.h` headers, indexing flags by `ilog2(bit)+1` so they can be rendered through generic flag walkers. The script is intentionally architecture-aware and tries to merge arch overrides with generic fallbacks; the main risk is regex-driven duplication/ordering complexity around included headers and excluded composite flags like `MAP_TYPE`.

# Research: sources/bpf-next/tools/perf/ui/browsers/header.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/header.c`
Small browser that turns `perf_header__fprintf_info()` output into a scrollable line list using `open_memstream`, in-place newline splitting, and the generic argv-backed browser. Its integration role is purely UI plumbing for session header inspection; the main behavioral detail is horizontal scrolling via a byte offset stored in `menu->priv`.

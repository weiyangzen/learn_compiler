# Research: sources/bpf-next/tools/perf/ui/browser.h

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/ui/browser.h`
Public contract for the generic browser subsystem: defines color-set ids and the `struct ui_browser` callback/state layout used throughout perf’s TUI code. The key study point is the interface shape itself: refresh/write/seek/filter callbacks plus shared cursor state (`index`, `top_idx`, `top`, `entries`) are what all specialized browsers in this subset build on.

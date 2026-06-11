# Research: sources/bpf-next/tools/perf/ui/browser.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/ui/browser.c`
Core TUI browser framework built on S-Lang: it handles colors, resizing, title/help lines, scrollbars, keyboard navigation, warning/help dialogs, and three backing-store styles (`list_head`, `rb_tree`, argv arrays). Important integration points are the callback contract from `ui_browser`, global `ui__lock` synchronization, and config-driven colors (`colors.*`); risks are the high amount of stateful index/top bookkeeping and the pervasive `void *` casting across heterogeneous container types.

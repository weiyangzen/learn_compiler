# Research: sources/bpf-next/tools/perf/ui/tui/setup.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/tui/setup.c`
Purpose: initialize and manage the S-Lang TUI frontend, including keyboard decoding, signal handling, resize handling, and backend registration.

Important symbols/configuration: `ui__init`, `ui__exit`, `ui__getch`, `ui__refresh_dimensions`, SIGWINCH/SIGTSTP/SIGCONT handlers, and `hist_browser__init_hpp()` call during init. Key constants from `keysyms.h` are interpreted here, including synthetic `K_TIMER`, `K_RESIZE`, `K_ERROR`.

Dependencies/integration: depends on S-Lang APIs, helpline/browser/progress setup, `perf_tui_eops`, and global `ui__lock`.

Risks: signal-heavy code and terminal-state restoration are fragile; `select`/escape-sequence handling is timing-sensitive; cleanup path uses `mutex_trylock` semantics that are easy to misread.

Study notes: this is the root of interactive TUI behavior; it explains where timer ticks and resize events come from.

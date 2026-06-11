# Research: sources/bpf-next/tools/perf/ui/tui/util.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/tui/util.c`
Purpose: TUI popup menus, input dialogs, info/help/question windows, and TUI-specific error ops.

Important symbols/configuration: `ui__popup_menu`, `ui_browser__input_window`, `ui__info_window`, `ui__question_window`, `ui__help_window`, `ui__dialog_yesno`, and `perf_tui_eops`. `popup_menu__run()` also exposes a mechanism for popup hotkeys via `keyp`.

Dependencies/integration: depends on generic `ui_browser` refresh/seek helpers, S-Lang drawing, `ui__getch`, helpline, and `ui__lock`.

Risks: input buffer is fixed at 50 bytes while caller-provided destination may be larger; no advanced line editing; warning/error dialogs allocate with `vasprintf`.

Study notes: many interactive paths in `browsers/hists.c` rely on these helpers.

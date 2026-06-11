# Research: sources/bpf-next/scripts/kconfig/nconf.gui.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/nconf.gui.c`
Purpose: ncurses UI utility layer for colors, centered text, dialogs, input boxes, and scrollable text windows. Key symbols/functions: attribute globals, `set_colors()`, `btn_dialog()`, `dialog_inputbox()`, `show_scroll_win_ext()`, `fill_window()`. Dependencies: ncurses/menu/panel primitives and constants from `nconf.h`. Integration role: shared rendering/interaction substrate used by `nconf.c` for all popups and help/search displays. Risks/study notes: manual cursor and buffer management dominates; scroll window uses pads and line/column math, so off-by-one issues or terminal resize behavior are likely bug surfaces.

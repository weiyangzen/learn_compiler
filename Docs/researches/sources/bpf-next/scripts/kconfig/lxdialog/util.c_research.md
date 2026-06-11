# Research: sources/bpf-next/scripts/kconfig/lxdialog/util.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/util.c`
Purpose: shared ncurses utility layer for `lxdialog`, covering themes, color initialization, screen clearing, box/button/title drawing, wrapped text printing, ESC handling, resize handling, and the global item-list implementation. Important areas are theme setters (`set_*_theme`), `init_dialog()`, `dialog_clear()`, `print_autowrap()`, `draw_box()/draw_shadow()`, `on_key_esc()`, and the `item_*` list helpers. Dependencies are ncurses and `dialog.h`. Integration role: foundational support code for all `lxdialog` widgets and `mconf`. Risks/study notes: heavy reliance on globals (`dlg`, item list pointers) simplifies the UI library but makes it single-instance and stateful.

# Research: sources/bpf-next/scripts/kconfig/gconf.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/gconf.c`
Purpose: GTK-based graphical Kconfig frontend with single/split/full tree views, editable values, help pane, load/save actions, and option visibility filtering. Important areas are global UI state (`view_mode`, `selected`, `browsed`, `show_*` toggles), tree population/update (`set_node`, `display_tree`, `update_trees`), event handlers for clicks/keypresses, and `init_main_window()` which binds the Glade UI and icons. Dependencies are GTK, `lkc.h`, generated/config core callbacks, and `SRCTREE`-based asset lookup. Integration role: one of the full-featured Kconfig frontends backed by the same symbol/menu engine as `conf` and `mconf`. Risks/study notes: it uses many globals, depends on external `.ui` and icon files not shown here, and row data stores raw `struct menu *` pointers so UI correctness relies on stable menu object lifetime.

# Research: sources/bpf-next/scripts/kconfig/mconf.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/mconf.c`
Purpose: ncurses `menuconfig` frontend implementing hierarchical or single-menu browsing, help/search, save/load, and symbol editing. Important areas are the large static help texts, menu trail/subtitle management, `build_conf()` for projecting `struct menu` trees into `lxdialog` items, specialized handlers like `conf_choice()`, `conf_string()`, `search_conf()`, and the main `conf()` loop that maps widget return codes to Kconfig actions. Dependencies are `list.h`, `xalloc.h`, `lkc.h`, `lxdialog/dialog.h`, and `mnconf-common.h`. Integration role: this is the primary interactive text UI over the shared Kconfig engine. Risks/study notes: the control flow is callback- and return-code-heavy, lots of behavior lives in globals (`single_menu_mode`, `show_all_options`, `current_menu`), and correct submenu rendering depends on prompt/type/tag conventions established in `build_conf()`.
